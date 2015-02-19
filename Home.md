To have a CRUD page for your model, you have to do the following steps :
### Creating the Model

First you need to create a model for your application, inside the models folder. The model should be extended from the eloquent class. You should add an attribute named $table to the model class which holds the name of the table that this model represents.
Example:

`class Category extends Eloquent {    `  <br />
     `protected $table = 'category';` <br />
`}`


### Modifying config file for laravel 4.2 :
If you are using the laravel 4.2 version of the panel, you can publish the config of the package by the following command :

`php artisan config:publish serverfireteam/panel`

It will create a `config.php` file in the folder `YourApplication\app\config\packages\serverfireteam\panel\` and it has the following contents: 

`return array (`<br/>
    `'crudItems' => array(`<br />
    `)    `<br />
`); `<br />
In order to get it working with our example just modify the array as the following array:

`return array (`<br />
    `'crudItems' => array(`<br />
        `"Categories" => "Category"`<br />
    `)    `<br/>
`); `<br />

### Modifying config file for laravel 5 :
In laravel 5 version of the panel, the `YourApplication\config\panel.php` file contains the configuration of the panel : 

`return array (`<br />
    `'crudItems' => array(`<br />
    `)    `<br />
`); `<br />

In order to get it working with our example just modify the array as the following array:

`return array (`<br />
    `'crudItems' => array(`<br/>
        `"Categories" => "Category"`<br />
    `)    `<br />
`); `<br />

for each entity you want to have CRUD links, you should add a pair of key and values to `crudItems ` array, the key is the text you need to be displayed on the link in menu and the value is the name of your model. The dashboard will look like this after these changes, a link to CRUD of categories is added to the left side of the page and a also a box that contains the same link. The link is like http://yourdomain/panel/Category/all.

![dashboard of panel](https://raw.githubusercontent.com/serverfireteam/panel/master/public/img/dashboard.png)

In order to get that link working we need to create a Controller.

### Creating the Controller:
To create a controller in your application, go to the controllers directory and create a controller, this file should extend from the CrudController of the package. Therefore you have to either add 
`use Serverfireteam\Panel\CrudController; ` or `extends \Serverfireteam\Panel\CrudController`


    class CategoryController extends CrudController {    
    
     public  function all($entity) {
        
        parent::all($entity); 
        
        $this->filter = \DataFilter::source(new Category());
        $this->filter->add('id', 'ID', 'text');
        $this->filter->add('name', 'Name', 'text');
        $this->finalizeFilter($this->filter);
        $this->filter->build();                
        $this->grid = \DataGrid::source($this->filter);
        $this->grid->add('id','ID', true)->style("width:100px");
        $this->grid->add('name','Name');
        $this->addStylesToGrid();                                 
        return $this->returnView(); 
    } 
   
    public function edit($entity) {
        
         parent::edit($entity);
              
       $this->edit = \DataEdit::source(new \Category());
        
        $this->edit->label('Edit Category');
        $this->edit->add('name','Name', 'text')->rule('required|min:5');
        $this->edit->add('description','description', 'text')->rule('required|min:5');
      
        return $this->returnEditView();
      }    
     }

The class extends from the CrudController and it should implement two methods of the class, all($entity) and edit($entity). This class is taking advantage of the Zofe/Rapyd package. You can find more details about it on the following link:
[Zofe/Rapyd](https://github.com/zofe/rapyd-laravel/wiki/)

if you already have a controller with the same name, or you need to use this class for any other purposes, just add a namespace to the controller and put it in a folder. Then add this to your config file `'controllers' => 'namespace\of\yourFile'`

For example,

     <?php
        namespace App\Controllers\panel;

       use Serverfireteam\Panel\CrudController;
       use \Illuminate\Routing\Controllers;

       class CategoryController extends CrudController {

Then you need to add this to the array returned in config file of panel :

        'controllers' => 'App\Controllers\panel'

Then the controllers will be automatically loaded from this namespace. 


**The all method**: 
It is responsible for displaying all the rows from the table that the model represents. In this example it will display all the Categories from Category table with the id and name attributes. The routes for it is automatically configured and you just need to type http://yourdomain/panel/Category/all in the browser and you will see a list of categories like this:


![List of Categories](https://raw.githubusercontent.com/serverfireteam/panel/master/public/img/all_categories.png)

**edit method (Add, edit and show Buttons)**:
By implementing the edit method, the buttons are automatically working 
buttons in interface. Add button is added to top left side of the list, by clicking on it you will be redirected to a page with the following url for adding new entities to your tables :
http://yourdomain/panel/{nameOfModel}/all 

In this example : 
http://yourdomain/panel/Category/edit

edit and show buttons are on the right side of each row in the list. By clicking on them you can either display or edit one of the entities of the list. The edit page looks like this: 

![Edit Category ](https://raw.githubusercontent.com/serverfireteam/panel/master/public/img/edit_category.png)



