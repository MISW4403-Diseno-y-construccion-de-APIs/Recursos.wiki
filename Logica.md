# ![](https://i.imgur.com/TxMjTBf.png) <a id="1capa"></a>La capa de lógica

* [Introducción](#1Intro)
* [La capa de lógica en nuestros proyectos](#12logica)
* [Inyección de Dependencias](#2inyeccion)
   * [Inyección de la persistencia en la lógica](#21inyeccion)
   * [Inyección de la lógica en el API ](#22inyeccion)
* [Validación de las reglas de negocio ](#3reglas)

## ![](https://i.imgur.com/SGWYM1c.png) <a id="1Intro"></a>Introducción
En la arquitectura de capas que estamos utilizando en nuestros proyectos, la capa de lógica de la aplicación o negocio se encarga de coordinar los llamados del API REST y el acceso a la capa de persistencia. Es una capa intermedia entre la implementación de los recursos y la base de datos.

Una de sus responsabilidades es ocuparse de validar reglas de negocio o de invocar servicios de otras aplicaciones. Algunas reglas de negocío, podrían ser, por ejemplo:

1.  Que el `ISBN` de un libro exista en el servicio internacional de ISBN.
2.  Que la fecha de publicación del libro sea mayor que la fecha de nacimiento del autor.

En el contexto de Spring, la lógica de la aplicación está implementada mediante _beans_, es decir, clases Java cuyo ciclo de vida es manejado por el contenedor de aplicaciones. En los proyectos del curso, las clases de la lógica estarán anotadas por `@Service` y como convención de nombramiento tendrań el sufijo _Service_, por ejemplo `CompanyService`. 



## ![](https://i.imgur.com/SGWYM1c.png) <a id="12logica"></a>La capa de lógica en nuestros proyectos

La Figura 1 presenta los elementos de la arquitectura de las aplicaciones que estamos desarrollando. La capa de lógica contiene las clases anotadas por `@Service` y son la fachada para el uso de los servicios que ofrece el _Backend_ de la aplicación. En los proyectos que estamos desarrollando el cliente del _Backend_ es un API REST (o las pruebas _junit_). Los objetos que maneja el _Backend_ y que transfiere entre las capas son entidades de persistencia, es decir, clase Java anotadas con `@Entity`.

>  El Backend no conoce DTOs ni Json ni ninguna otra representación de los recursos. 

|![Figura 1](https://github.com/Uniandes-isis2603/recursos-isis2603/blob/master/imagesWiki/LogicaArq.PNG)|
|  :---:  |
|Figura 1|

El  diagrama de clases de la Figura 2 presenta para dos módulos su fachada `AuthorService` y `EditorialService`, y su relación con la capa de persistencia. El diagrama no lo muestra pero, cuando la lógica invoca métodos en la persistencia, lo que viajan son entidades. En este caso `AuthorEntity` y `EditorialEntity`.

|![Figura 2](https://uniandes-isis2603.github.io/recursos-isis2603/imagesWiki/LogicLayer.png)| 
|  :---:  |
|Figura 2|

Veamos ahora cómo la lógica se comunica con la persistencia a través de la inyección de dependencias. 

## ![](https://i.imgur.com/SGWYM1c.png) <a id="2inyeccion"></a>Inyección de Dependencias

La mayoría de las aplicaciones en Java utilizan recursos y servicios, tales como fuentes de datos o servicios web externos. El uso de estos recursos se convierte en algo simple en Spring mediante la inyección de dependencias.

La inyección de dependencias permite que un recurso `A` declare una dependencia a un recurso `B` y delega la resolución de la misma al contenedor. El contenedor se ocupa de resolver y entregar una instancia del recurso `B` y se lo "inyecta" al recurso `A`. 

Veamos dos ejemplos: i) el controlador inyectando la lógica y ii) la lógica inyectando la persistencia. 



### ![](https://i.imgur.com/SGWYM1c.png) <a id="21inyeccion">Inyección de la persistencia en la lógica

La clase de la lógica de `company` define una variable para acceder a la persistencia de tipo `CompanyRepository`. Utilizamos la anotación `@Autowired` para indicarle al contenedor que en ejecución "inyecte", es decir, haga que la variable apunte a un objeto de una clase que `CompanyRepository`.

```java
@Service
public class CompanyService {

    @Autowired
    private CompanyRepository repository;
  ... 
}
```

### ![](https://i.imgur.com/SGWYM1c.png) <a id="22inyeccion"> Inyección de la lógica en el API 

En el contexto de nuestro ejemplo tenemos que el API Rest implementado en los controladores, para el ejemplo, `CompanyController`, define una variable cuyo tipo es una interface de la lógica. Utilizamos la anotación `@Autowired` para indicarle al contenedor que en ejecución "inyecte", es decir, haga que la variable apunte a un objeto de una clase que implementa esa interfaz.

```java
@RestController
@RequestMapping("/authors")
public class CompanyController {

    @Autowired
    private CompanyService companyService;
    ... 
}
```
# ![](https://i.imgur.com/SGWYM1c.png) <a id="3reglas"></a>Validación de las reglas de negocio

La lógica de la aplicación es responsable de comunicar la capa de controladores (o recursos) con la persistencia. Esta capa no sabe de `DTOs` y solo manipula objetos `Entity`. Esta capa es responsable además de verificar reglas de negocio. 

Para ilustrar verificaciones de reglas de negocio en nuestro ejemplo hemos definido las siguientes:

1.  No puede haber dos compañías con el mismo nombre
2.  No puede haber dos departamentos de la misma compañía con el mismo nombre
3.  Un empleado no puede tener un salario superior a 50 millones.

Vamos a explicar la primera regla de negocio. Esta se debe validar en dos ocasiones: cuando se crea una nueva compañía y cuando se modifica una compañía que ya existe. El siguiente fragmento de código presenta el método en la lógica para crear una compañía. 

La lógica recibe el objeto `CompanyEntity` que se quiere crear. Este es un objeto enviado por el API. Lo primero que debe hacer es llamar a la persistencia para que consulte en la base de datos si ya existe una compañía con el nombre de la que se quiere crear (método `findByName`). Si ya existe, significa que la regla de negocio no se está validando y en ese caso se dispara una excepción. Si no existe se procede con la creación de la nueva compañía a través de la persistencia.

```java
@Service
public class CompanyService {

  @Autowired
  private CompanyRepository repository;
  
  ...
  @Transactional
  public CompanyEntity createCompany(CompanyEntity entity) throws IllegalOperationException {
    List<CompanyEntity> alreadyExist = repository.findByName(entity.getName());
    if(!alreadyExist.isEmpty()) {
        throw new IllegalOperationException("Ya existe una compañía con ese nombre");
    } else {
        return repository.save(entity);
    }
  } 
...
}
```

La validación de la segunda regla de negocio "No puede haber dos departamentos de la misma compañía con el mismo nombre" se debe hacer al momento de crear un departamento en la lógica del departamento.

En este ejemplo, se decidió en el API REST que para crear un departamento se debe hacer a través de la compañía al que pertenece:
```java
POST /companies/123/department
```

supongamos que el JSON es:
```json
{ 
  "name" : "Relaciones Públicas"
}
```

En la lógica `DepartmentService` tenemos el método de creación de un departamento dada una compañía (a partir de su id) donde se debe verificar la regla de negocio. El siguiente fragmento de código presenta el método en la lógica para crear un departamento.  Note que, debido a nuestro diseño del API, la signatura de método `createDepartment`recibe como parámetro el identificador de la compañía y el entity que viene del API como una conversión del DTO que traía el JSON. Luego se llama a un método de la persistencia que busca si para la compañía identificada con companyId ya existe un departamento con el nombre dado. Si ya existe, se dispara la excepción y si no, se invoca la creación del departamento. Antes de crear el departamento, se verifica que la compañía con el id exista. Si no, se lanza la excepción `EntityNotFoundException`.

```java
@Service
public class DepartmentService {
  ...
  public DepartmentEntity createDepartment(Long companyId, DepartmentEntity entity) throws BusinessLogicException {
    DepartmentEntity alreadyExist = getDepartmentByName(companyId, entity.getName());
    if (alreadyExist != null) {
     throw new IllegalOperationException("Ya existe un departamento con ese nombre en la compañía");
    } else {
      Optional<CompanyEntity> company = companyRepository.findById(companyId);
      if(company.isEmpty()){
        throw new EntityNotFoundException("No existe una compañía con ese id");
      }
      entity.setCompany(company.get());
      return departementRepository.save(entity);
    }
  }
...
}
```


---
Este libro fue creado para el curso ISIS2603 Desarrollo de Software en Equipos en la Universidad de los Andes. Desarrollado por Rubby Casallas con la colaboración de César Forero, Kelly Garcés, Jaime Chavarriaga y José Bocanegra. Universidad de los Andes, Bogotá, Colombia. 2021.


