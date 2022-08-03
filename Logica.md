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

1.  Que no se puede eliminar un museo que no exista
2.  Que no se puede elimnar una obra de arte que no está asociada a un museo. 

En el contexto de Nest.js, la lógica de la aplicación está implementada mediante una clase TypeScript cuyo ciclo de vida es manejado por el servidor. En los proyectos del curso, las clases de la lógica estarán anotadas por `@Injectable()` y como convención de nombramiento tendrań el sufijo _Service_, por ejemplo `MuseumService`. 

## ![](https://i.imgur.com/SGWYM1c.png) <a id="12logica"></a>La capa de lógica en nuestros proyectos

La Figura 1 presenta los elementos de la arquitectura de las aplicaciones que estamos desarrollando. La capa de lógica contiene las clases del servicio anotadas por `@Injectable()` y son la fachada para el uso de los servicios que ofrece el _Backend_ de la aplicación. En los proyectos que estamos desarrollando el cliente del _Backend_ es un API REST (o las pruebas unitarias). Los objetos que maneja el _Backend_ y que transfiere entre las capas son entidades de persistencia, es decir, clases anotadas con `@Entity`.

|![Figura 1](https://github.com/MISW4403-Diseno-y-construccion-de-APIs/Recursos/blob/main/images/Layers.png)|
|  :---:  |
|Figura 1|

El  diagrama de clases de la Figura 2 presenta para dos módulos su fachada `MuseumService` y `ArtworkService` y su relación con la capa de persistencia. El diagrama no lo muestra pero, cuando la lógica invoca métodos en la persistencia, lo que viajan son entidades. En este caso `MuseumEntity` y `ArtworkEntity`.

|![Figura 2](https://github.com/MISW4403-Diseno-y-construccion-de-APIs/Recursos/blob/main/images/Fachada.png)| 
|  :---:  |
|Figura 2|

Veamos ahora cómo la lógica se comunica con la persistencia a través de la inyección de dependencias. 

## ![](https://i.imgur.com/SGWYM1c.png) <a id="2inyeccion"></a>Inyección de Dependencias

La mayoría de las aplicaciones en Nest.js utilizan servicios tales como fuentes de datos o servicios web externos. El uso de estos recursos se convierte en algo simple en Nest.js mediante la inyección de dependencias.

La inyección de dependencias permite que un recurso `A` declare una dependencia a un recurso `B` y delega la resolución de la misma al contenedor. El contenedor se ocupa de resolver y entregar una instancia del recurso `B` y se lo "inyecta" al recurso `A`. 

Veamos dos ejemplos: i) el controlador inyectando la lógica y ii) la lógica inyectando la persistencia. 

### ![](https://i.imgur.com/SGWYM1c.png) <a id="21inyeccion">Inyección de la persistencia en la lógica

La clase de la lógica de `museum` define una variable para acceder a la persistencia de tipo `Repository<MuseumEntity>`. Utilizamos la anotación `@AInjectRepository(MuseumEntity)` para indicarle al contenedor que en ejecución "inyecte", es decir, haga que la variable apunte a un objeto de una clase `Repository<MuseumRepository>`.

```java
@Injectable()
export class MuseumService {
    constructor(
        @InjectRepository(MuseumEntity)
        private readonly museumRepository: Repository<MuseumEntity>
    ){}
```

### ![](https://i.imgur.com/SGWYM1c.png) <a id="22inyeccion"> Inyección de la lógica en el API 

En el contexto de nuestro ejemplo tenemos que el API REST implementado en los controladores, para el ejemplo, `MuseumController`, define una variable cuyo tipo es una interface de la lógica. Utilizamos un parámetro como parte del constructor del controlador para indicarle al contenedor que en ejecución "inyecte", es decir, haga que la variable apunte a un objeto de una clase que implementa esa interfaz.

```java
@Controller('museums')
export class MuseumController {
    constructor(private readonly museumService: MuseumService) {}
   ...
}
```
# ![](https://i.imgur.com/SGWYM1c.png) <a id="3reglas"></a>Validación de las reglas de negocio

La lógica de la aplicación es responsable de comunicar la capa de controladores (o recursos) con la persistencia. Esta capa es responsable además de verificar reglas de negocio. 

Para ilustrar verificaciones de reglas de negocio en nuestro tomaremos la siguiente:

- No se puede actualizar un museo que no exista.

Vamos a explicar esta regla de negocio. Esta se debe validar cuando se actualiza un museo. El siguiente fragmento de código presenta el método en la lógica para crear una compañía. 

```java
async update(id: string, museumDto: MuseumDto): Promise<MuseumEntity> {
        const museum: MuseumEntity = await this.museumRepository.findOne({where:{id}});
        if (!museum)
          throw new BusinessLogicException("The museum with the given id was not found", BusinessError.NOT_FOUND);
       
        museum.name = museumDto.name;
        museum.description = museumDto.description;
        museum.address = museumDto.address;
        museum.city = museumDto.city;
        museum.image = museumDto.image;
     
        return await this.museumRepository.save(museum);
    }
```

La lógica recibe el id del museo que se quiere actualizar y el objeto `MuseumDto` el cual contiene los nuevos valores del museo. Este es un objeto enviado por el API. Lo primero que debe hacer es llamar a la persistencia para que consulte en la base de datos si existe un museo con ese id. En caso de que no exista significa que la regla de negocio no se está validando y en ese caso se dispara una excepción. En caso de que exista se continúa con la actualización del museo.

---
Este libro fue creado para el curso MISW4403: Diseño y construcción de APIs. Desarrollado por José Bocanegra. Universidad de los Andes, Bogotá, Colombia. 2022.


