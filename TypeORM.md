# ![](https://i.imgur.com/TxMjTBf.png) <a id="1modelo"></a> Entidades y persistencia con TypeORM.

* [Introducción](#1Intro)
* [El mapeo de los objetos a las tablas](#11mapeo)
  * [Anotaciones básicas para definir las Entidades](#12anotaciones)
* [Acceso a la base de datos utilizando TypeORM.](#2acceso)
  * [Contexto de Persistencia y ciclo de vida de las entidades](#23contexto)
* [Referencias y material complementario ](#24referencias) 
* [Relaciones entre las clases](#3relaciones)
  * [Relaciones OneToMany y ManyToMany](#21tomany)
  * [Relaciones OneToOne y ManyToOne](#22toone)

## ![](https://i.imgur.com/SGWYM1c.png) <a id="1Intro"></a>Introducción
Los desarrolladores de aplicaciones en lenguajes de programación orientados por objetos (OO), como Typescript, cuyos datos son persistidos en bases de datos relacionales, enfrentan un problema conocido como _impedance mismatch_. Este problema se crea por la no concordancia entre la forma de modelar los datos en OO y en relacional. El desarrollador debe hacer un esfuerzo para "traducir" de un lado para otro. La Figura 1 ilustra el problema. El elemento llamado "Mapping" tiene la responsabilidad de realizar la correspondencia entre los modelos.

|![Figura 1](https://i.imgur.com/2RArRMp.png)|
|  :--:  |
|Figura 1. Tomada de https://www.service-architecture.com/articles/object-oriented-databases/impedance_mismatch.html|

Para ayudar a los desarrolladores a resolver el problema, existen los Object-relational mapping (ORM). En el mundo de Typescript, el más popular es TypeORM. TypeORM ofrece servicios para realizar las correspondencias o _Mappings_ entre los objetos y las tablas relacionales y servicios para acceder a la base de datos. Es un conjunto de interfaces independientes de un proveedor específico y existen varias implementaciones como por ejemplo _DataMapper_ y _ActiveRecord_.

## ![](https://i.imgur.com/SGWYM1c.png) <a id="11mapeo"></a>El mapeo de los objetos a las tablas

En TypeORM se utilizan anotaciones sobre las clases, atributos y métodos para definir la correspondencia entre los objetos y las tablas. Una clase anotada con `@Entity` corresponderá con una tabla. Por defecto, el nombre de la clase será el nombre de la tabla y cada uno de los atributos de tipo básico de la clase corresponderá con una columna de la tabla. La Figura 2 muestra un ejemplo simple donde la clase llamada `Museum` (anotada con `@Entity`) tiene tres atributos simples (`id`, `name`, `description`,`address`,`city`,`image`) es _mapeada_ a una tabla del mismo nombre que tiene tres columnas. También hay una correspondencia entre los tipos de datos: Los tipos `number` se convierten en `INTEGER` y los tipos `string` se convierten en `VARCHAR`.

|![Figura 2](https://github.com/MISW4403-Diseno-y-construccion-de-APIs/Recursos/blob/main/images/TypescriptEntity-DatabaseTable.png)|
|  :--:  |
|Figura 2|

Como se observa en la Figura 3, cada instancia de la clase `Museum` puede convertirse en una fila en la tabla `MUSEUM`. Luego, al cambiar los valores de los atributos de los objetos, estos valores se cambiarán también en la fila donde están guardados.

|![Figura 3](https://github.com/MISW4403-Diseno-y-construccion-de-APIs/Recursos/blob/main/images/MuseumInstance-DatabaseRow.png)|
|  :--:  |
|Figura 3|

> En nuestra convención de nombramiento, al nombre de cada clase del modelo conceptual que se convierte en una entidad se le asigna el mismo nombre. Si la clase en el modelo conceptual era, por ejemplo, `Museum`, en el modelo de entidades tendrá este mismo nombre.

## ![](https://i.imgur.com/SGWYM1c.png) <a id="12anotaciones"></a>Anotaciones básicas para definir las Entidades

En la [Sección de decoradores de TypeORM](https://typeorm.io/decorator-reference) que hace parte de la documentación de TypeORM podemos encontrar el detalle y ejemplos de cada una de las anotaciones utilizadas para definir la metadata que le permitirá al proveedor de TypeORM generar las correspondencias entre el modelo objetos y el modelo relacional. La siguiente tabla presenta un pequeño resumen de algunas de las anotaciones utilizadas en los ejemplos de este libro.

| Anotación (Decorador) | Descripción | Atributos |
|:---:|:---:|:---:|
|@Entity|Sobre una clase. La clase corresponderá con una tabla en la BD relacional.|`name` el nombre de la entidad en los queries. Por defecto es el nombre de la clase.|
|@Column|Sobre un atributo. Especifica la relación entre un atributo de la clase y una columna de la tabla. Por defecto cada atributo será una columna.|`name` nombre la columna. Por defecto es el mismo nombre del atributo<br><br>`type` tipo de la columna. Por defecto se crea una correspondencia de acuerdo al tipo asignado en Typescript<br><br>`length` para los atributos de tipo string indica la longitud máxima. Por defecto el valor es 255.<br><br>`nullable` indica si el campo de la columna puede ser nulo. Por defecto es `false`<br><br>`default` determina un valor por defecto para la columna<br><br>`unique` indica si el campo de la columna debe ser único o no. Por defecto es `false`|
|@PrimaryColumn|Sobre un atributo. Especifica la llave o las llaves primarias de la entidad.||
|@PrimaryGeneratedColumn|Sobre un atributo. Utilizado para generar automáticamente el valor de las llaves primarias.|`strategy` define la estrategia de generación del valor de la llave primaria. Esta estrategia puede ser:<br>`increment`: incrementa el número<br>`identity` (solo para PostgreSQL 10+)<br>`uuid`: genera un string uuid único<br>`rowid` (solo para CockroachDB)|

Veamos el ejemplo en typescript de la entidad <span style="font-family:courier new,courier,monospace">Museum</span>:

```typescript
import { Artwork } from 'src/artwork/artwork.entity';
import { Exhibition } from 'src/exhibition/exhibition.entity';
import { Entity, PrimaryGeneratedColumn, Column, OneToMany } from 'typeorm';

@Entity()
export class Museum {
    @PrimaryGeneratedColumn()
    id: number;

    @Column()
    name: string;

    @Column()
    description: string;

    @Column()
    address: string;

    @Column()
    city: string;

    @Column()
    image: string;
}
```

Tenemos que la clase debe estar anotada por `@Entity`, el atributo id, que fue definido como la llave primaria está anotado por `@PrimaryGeneratedColumn` y las demás columnas tienen la anotación `@Column` que puede o no tener atributos.

# ![](https://i.imgur.com/TxMjTBf.png)  <a id="2acceso"></a> Acceso a la base de datos utilizando TypeORM.

Como vimos en la sección anterior el concepto de `Entity` en TypeORM permite representar objetos persistentes que se guardan en registros de la base de datos.

La clase `Repository` es una herramienta de TypeORM para acceder a la base de datos. Tiene servicios para crear objetos persistentes, obtenerlos, borrarlos y  crear queries personalizadas. 

En el siguiente ejemplo se está definiendo una clase `MuseumRepository` que extiende de `Repository`.

```typescript

@EntityRepository(Museum)
export class MuseumRepository extends Repository<Museum> {
    
}

```

La decisión de diseño para la capa de persistencia consiste en tener una instancia de la clase Repository directamente en la clase service (es decir en la capa de lógica) para responder a los servicios básicos CRUD. Cada instancia de la clase de persistencia tiene acceso a los métodos:

||Método|Parámetros|Retorno|
|:---:|:---:|:---:|:---:|
|C|save|El objeto de la entidad que se quiere persistir.|El objeto que se persistió incluido el `id`(llave primaria) que la base de datos generó.|
|R|findOne|`id`: llave primaria de la entidad que se va a buscar<br>`options`: objeto con opciones para obtener la entidad. Una de estas opciones es `relations` que es un array de strings que indican las relaciones con las que que se quieren obtener (el detalle).|Objeto de la entidad correspondiente.|
|R|find|`options`: objeto con opciones para obtener todas las entidades.|Retorna la colección de todos los objetos que existen en la base de datos de la entidad correspondiente.|
|U|save|El objeto de la entidad que se quiere actualizar.|El objeto actualizado.|
|D|remove|El objeto de la entidad que se quiere eliminar.|El objeto eliminado.|

Una clase de persistencia puede tener muchos otros métodos adicionales al CRUD, la mayoría de estos pueden estar relacionados con consultas y cálculos sobre la base de datos. Por ejemplo, se puede definir un método que se ocupa de devolver un museo que coincide con un nombre dado.

||Método|Parámetros|Retorno|
|:---:|:---:|:---:|:---:|
|R|findByName|`name`: nombre del museo.|Objeto de la entidad correspondiente si la encuentra.|

Cuya implementación en la clase `MuseumRepository` se vería de la forma.

```typescript

    findByName(name: string) {
        return this.findOne({ name });
    }

```

## ![](https://i.imgur.com/SGWYM1c.png) <a id="23contexto"></a>Contexto de Persistencia y ciclo de vida de las entidades

Cuando un objeto de una clase anotada con `Entity` es creado, este está en un estado que no tiene, todavía, ninguna relación con la base de datos. Cuando el objeto es persistido o cuando un objeto es obtenido de la base de datos, queda en un estado manejado (_Managed_) por TypeORM. Cuando estos objetos son removidos o separados de su manejador (_detach_) salen del estado _Managed_ (ver Figura 4).

|![Figura 4](https://i.imgur.com/EGdmMKZ.png)|
|  :--:  |
|Figura 4. Imagen tomada de: [ObjectDB](http://www.objectdb.com/java/jpa/persistence/managed)|

El Contexto de Persistencia es el conjunto de todos los objetos (entidades) que se encuentran en el estado manejado por TypeORM (_Managed_ en la figura). Cada _Entity Manager_ tiene su propio contexto de persistencia.

A estos objetos en el contexto de persistencia les ocurre:

1.  Acceso Base de datos: solo hay una representación en memoria para un objeto (_entity_) dado y si se pregunta por ese objeto y ya está en el contexto no se accede de nuevo a la base de datos.
2.  Actualizaciones automáticas: si se cambia el valor de un atributo en uno de estos objetos, ese valor se cambiará automáticamente en la base de datos (sin necesidad de hacer una actualización explícita. Si los objetos tienen atributos que representan relaciones con otros objetos y estos atributos están anotados con el atributo `cascade: true`, `cascade: ["insert"]` o `cascade: ["update"]`, también se actualizarán esos objetos relacionados.

## ![](https://i.imgur.com/TeVYj8m.png) <a id="24referencias"></a>Referencias y material complementario 

*   [Documentación arquitectura TypeORM](https://typeorm.io/)

# ![](https://i.imgur.com/TxMjTBf.png) <a id="3relaciones"></a>Relaciones entre las clases

Vamos a utilizar el diagrama conceptual de la Figura 5, para explicar cómo con TypeORM se define, desde las clases en Typescript utilizando anotaciones, la correspondencia con las tablas.  

|![Figura 5](https://github.com/Uniandes-isis2603/recursos-isis2603/blob/master/imagesWiki/JPACompany.PNG)|
|  :--:  |
|Figura 5|

Cada relación entre las clases debe anotarse de acuerdo con la semántica de la relación. Si tomamos el modelo de clases en la figura anterior, podemos ver que hay dos relaciones:

1.  La entidad `Company` tiene una relación  con la entidad `Department`:
    1. Una compañía puede tener muchos departamentos (_one to many_)
    2. Un departamento le pertenece a una única compañía (_many to one_)

2.  La entidad `Department` tiene una relación con la entidad `Employee`:
    1. Un departamento tiene muchos empleados (_one to many_)
    2. Un empleado trabaja para un departamento (_many to one_)

Podemos utilizar un diagrama de clases con anotaciones (ver Figura 6) para reflejar nuestras decisiones de diseño. En el siguiente diagrama mostramos la relación entre _Company_ y _Department_. En términos de las entidades, esta relación es bidireccional, es decir, una compañía puede tener muchos departamentos (_one to many_) y un departamento le pertenece a una única compañía (_many to one_). 

Note que lo más importante es definir las propiedades del extremo de la relación. En el caso del extremo `departments`, la propiedad de cardinalidad dice `OneToMany` y que está `mappedBy`, es decir, el atributo correspondiente al otro lado se llama `company`. <!-- El extremo `departments` también tiene seleccionada la opción `fectch = FetchType.LAZY` que significa que cuando cargue una compañía, no cargue al mismo tiempo los departamentos sino que lo haga "perezosamente" hasta cuando los necesite. Esto puede tener un impacto importante en el desempeño de la aplicación. -->

En el caso del extremo `company`, la cardinalidad es `ManyToOne`.

|![Figura 6](https://uniandes-isis2603.github.io/recursos-isis2603/imagesWiki/Entities.png)|
|  :--:  |
|Figura 6|

La relación entre `Department` y `Employee` se modela de la misma forma que la anterior. 

Ahora veamos la implementación de este modelo en Typescript. Los extremos se convierten en atributos de las clases. Tomemos la clase `Company`: en el caso del extremo `departments`, este será un atributo de la clase `Department` que tendrá las anotaciones correspondientes de la cardinalidad y de las demás propiedades. Como este atributo es de cardinalidad `OneToMany`, su tipo de dato debe ser una colección, por ejemplo, `Department[]`. 


Veamos el código: 

```typescript
@Entity()
export class Company{
    @PrimaryGeneratedColumn()
    id: number;

    @Column()
    name: string;

    @OneToMany(() => Department, department => department.company)
    departments: Department[];
}
```

En la clase `Departmen` debe obligatoriamente definirse el atributo `company` al que se hace referencia en la anotación `OneToMany`. Podemos ver a continuación el código de la clase `Department` para ver cómo se definió el atributo `company` y también para ver cómo se define el extremo que relaciona `Department` y `Employee`, en este caso llamado `employees`: 

```typescript
@Entity()
export class Department {
    @PrimaryGeneratedColumn()
    id: number;

    @Column()
    name: string

    @ManyToOne(() => Company, company => company.departments)
    company: Company;

    @OneToMany(() => Employee, employee => employee.department)
    employees: Employee[];
}

```

Finalmente, este es el código de la clase `EmployeeEntity`:

```typescript
@Entity()
export class Employee {

    @PrimaryGeneratedColumn()
    id: number;

@Entity()
export class Employee {
    @PrymaryGeneratedColumn()
    id: number;

    @Column()
    firstName: string;

    @Column()
    lastName: string;

    @Column()
    salary: number;

    @ManyToOne(() => Department, department => department.employees)
    department: Department;
}
```


## ![](https://i.imgur.com/SGWYM1c.png) <a id="21tomany"></a>Relaciones OneToMany y ManyToMany

Sirven para anotar atributos cuyo tipo es una colección de objetos de alguna clase anotada con `@Entity`.

|Anotación|Descripción|Atributos|
|:---:|:---:|:---:|
|@OneToMany|Se aplica sobre un atributo que representa una relación que indica que el objeto fuente, es decir el objeto de la clase que tiene el atributo, tiene una colección (many) de objetos de la clase del destino.|`typeFunctionOrTarget`: indica el nombre del atributo en el destino que representa la relación inversa.<br><br>`options`: Opciones adicionales para la relación, algunas de estas son:<br>`cascade`: permite definir si las operaciones sobre la fuente se propagarán al destino. Por ejemplo si se borra la fuente que se borren los destinos.<br>`eager`: para indica que los destinos se cargan al mismo tiempo con la fuente.<br>`lazy`: indica que los destinos no se cargan sino hasta cuando se necesitan.<br>`onDelete`: Especifica cómo debería comportarse la llave foránea del objeto referenciado, cuando se borra.

## ![](https://i.imgur.com/SGWYM1c.png) <a id="22toone"></a> Relaciones OneToOne y ManyToOne

Sirven para anotar atributos cuyo tipo es una clase anotada con `@Entity`.

Una relación `OneToOne` en Typescript es cuando el objeto origen tiene un atributo que hace referencia a otro objeto destino. Las relaciones en Typescript y TypeORM son unidireccionales, es decir, si un objeto origen hace referencia a un objeto destino no existe ninguna garantía de que el objeto destino también tenga una relación hacia el objeto origen, a menos que la relación inversa sea definida explícitamente. Esto es diferente en una base de datos relacional, en el que las relaciones se definen a través de llaves foráneas y las consultas, en ambos sentidos, se pueden realizar utilizando estas llaves.

---
Este libro fue creado para el curso ISIS2603 Desarrollo de Sw en Equipos en la Universidad de los Andes. © Desarrollado por Rubby Casallas con la colaboración de César Forero, Kelly Garcés, Jaime Chavarriaga y José Bocanegra. Universidad de los Andes, Bogotá, Colombia. 2021.