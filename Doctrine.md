
## Doctrine

All commands described in this documentation are specific to Mac OS. They may have to be adjusted for an other operating system.


To be able to use Doctrine and annotations (ORM) in the project, two modules have to be declared in the `application.config.php` file:

```php
return [
    'modules' => [
        'DoctrineModule',
        'DoctrineORMModule',
        ...
    ],
];
```

### Entities - Database schema

1. Doctrine settings

The data are stored in a MySQL database. Warehouse project uses Doctrine which allows to generate the database schema using the entities annotations (available in [\module\Warehouse\src\Warehouse\Entity](https://github.com/FlorenceColas/warehouse/tree/master/module/Warehouse/src/Warehouse/Entity)). 

:heavy_exclamation_mark: **It is discourage to do these commands in a production environment.** :heavy_exclamation_mark:

To generate the schema, Doctrine needs to know the settings to connect the database. They are listed in the application configuration files:

* `doctrine.local.php`:

```php
return [
    'doctrine' => [
        'connection' => [
            'orm_default' => [
                'driverClass' => 'Doctrine\DBAL\Driver\PDOMySql\Driver',
                'params' => [
                    'driver' => 'pdo_mysql',
                    'host' => 'localhost',
                    'port' => '3306',
                    'user' => 'user',
                    'password' => 'passord',
                    'dbname' => 'warehouse',
                    'driverOptions' => array(
                        1002=>'SET NAMES utf8'
                    )
                ],
            ],
        ],
    ] ,
];
```

* `doctrine.global.php`:

```php
return [
    'doctrine' => [
        'driver' => [
            __NAMESPACE__.'Driver' => [
                'class' => 'Doctrine\ORM\Mapping\Driver\AnnotationDriver',
                'cache' => 'array',
                'paths' => [
                    'module/'.__NAMESPACE__.'/src/'.__NAMESPACE__.'/Entity',
                ],
            ],
            'orm_default' => [
                'drivers' => [
                    __NAMESPACE__.'\Entity' => __NAMESPACE__.'Driver',
                ],
            ],
        ],
    ],
];
```

2. ORM annotations

Here is a exhaustive list of ORM annotations:

* To declared an entity repository - needed to use complex queries:

`@ORM\Entity(repositoryClass="Warehouse\Repository\UserRepository")`

* To associate the table name to the entity:

`@ORM\Table(name="user")`

* To declare a property as key table:

`@ORM\Id`

* For key property, to specify it is filed in with auto incrementation:

`@ORM\GeneratedValue(strategy="AUTO")`

* To declare the column type (integer, string, datetime, text, decimal...):

`@ORM\Column(type="integer", nullable=false)`

`@ORM\Column(type="string", length=50)`

`@ORM\Column(type="datetime", nullable=true)`

`@ORM\Column(type="text", nullable=false)`

`@ORM\Column(type="decimal", precision=6, scale=2)`

* To order column by default:

`@ORM\OrderBy({"sequence" = "ASC"}) `

* Relational annotations:

    * ManyToOne relation: it is automatically associate to OneToMany in the joined table

     ```php
     class RecipeAttachment {
        ...         
        /**
        * @ORM\ManyToOne(targetEntity="Recipe", inversedBy="recipeattachments")
        * @ORM\JoinColumn(name="recipe_id", referencedColumnName="id", nullable=true)
        */
        private $recipe;
        ...
     }
    ```

    * OneToMany relation

    ```php
    class RecipeAttachment {
        ...     
        /**
        * @ORM\OneToMany(targetEntity="RecipeAttachment", mappedBy="recipe", cascade={"persist","remove"})
        */
        protected $recipeattachments;
        ...
    }
    ```

3. Schema creation

First of all, the schema has to be existing in MySQL. To create the tables (based on the entities definition), open a Terminal windows and go to your root project folder and run the following command:

```
php public/index.php orm:schema-tool:create
```
![create schema](https://github.com/FlorenceColas/warehouse/raw/master/images/create_schema.png)

4. Schema update

In case of modification in the entities, the schema can be synchronized with the following command:
```
php public/index.php orm:schema-tool:update --force
```
![update schema](https://github.com/FlorenceColas/warehouse/raw/master/images/update_schema.png)


5. Schema validation

A command exists to verify the mapping done in the entities and the synchronization between the schema and these entities.
To validate the schema, run the following command:

```
php public/index.php orm:validate-schema
```
![validate schema](https://github.com/FlorenceColas/warehouse/raw/master/images/validate_schema.png)
![validate schema not sync](https://github.com/FlorenceColas/warehouse/raw/master/images/validate-schema-not-sync.png)
![validate schema without db](https://github.com/FlorenceColas/warehouse/raw/master/images/validate_schema_without_db.png)

### Data reading and persistence

Annotations allow to simplify the handling of tables, entities, forms and validations in ZF2.

1. Read

First of all, the entity needs a corresponding repository class. This class will contains functions like `findById`. 

The repository class is not absolutely needed if you only have `findBy` queries, but as soon as you have to include a `where` or `order` statement, it is mandatory. Take a look to the repository folder [here](https://github.com/FlorenceColas/warehouse/tree/master/module/Warehouse/src/Warehouse/Repository).

Here is the syntax to read a specific record in the database (i.e. the recipe with id = 3):

```php
$em = $this->getServiceLocator()->get('doctrine.entitymanager.orm_default');

$recipe = $em->getRepository('Warehouse\Entity\Recipe')->findByRecipeId(3);
```

That's it. Then you just have to bind to the form and all the fields will be filled in automatically with data.

```php
$form->bind($recipe[0]);
```

2. Create / Update

To create or update a record, you have to use `persist` function. Don't forget to terminate with `flush` function to confirm the action.

```php
$em->persist($recipe);
$em->flush();
```

3. Delete

To delete a record, you have to use `remove` function. Don't forget to terminate with `flush` function to confirm the action.

```php
$em->remove($recipe);
$em->flush();
```
