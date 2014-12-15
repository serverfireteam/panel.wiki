To have a CRUD page for your model, you have to do the following steps,
### Create Model

Firstly need to create a model in your application, inside the models folder which extends from eloquent class, add an attribute and call it $table to class it should hold the name of the table, which the model represents.
Example:

`class Category extends Eloquent {    `  <br />
     `protected $table = 'category';` <br />
`}`

After you need to create a controller in your application, go to the controllers directory and create a controller, this file should extend from the CrudController of the package.


`class CategoryController extends CrudController{`
    
    
    `public  function all($entity){`
        
        `parent::all($entity); `
        
        `$this->filter = \DataFilter::source(new Company());`
        `$this->filter->add('id', 'ID', 'text');`
        `$this->filter->add('name', 'Name', 'text');`
        `$this->filter->submit('search');`
        `$this->filter->reset('reset');`
        `$this->filter->build();`
                
        `$this->grid = \DataGrid::source($this->filter);`
        `$this->grid->add('id','ID', true)->style("width:100px");`
        `$this->grid->add('name','Name');`
        `$this->addStylesToGrid();           `
                       
        `return $this->returnView();`
    `}`                       
    `public function edit($entity){`
        
        `parent::edit($entity);`
              
        `$this->edit = \DataEdit::source(new \Company());`
        
        `$this->edit->label('Edit User');`
        `$this->edit->link("rapyd-demo/filter","Articles", "TR")->back();`
        `$this->edit->add('name','Name', 'text')->rule('required|min:5');`
        `$this->edit->add('description','description', 'text')->rule('required|min:5');`
      
        `return $this->returnEditView();`
    `}`
    
`}`

The class extends from the CrudController and it should implements 2 methods of the all($entity) and edit($entity). This class is taking advantage of the Zofe/Rapyd package. You can find more details about it on the following link:
[Zofe/Rapyd](http://www.rapyd.com/)

### The all method: 
is responsible for displaying all the rows in the table which models represents in this case it will display all the Categories in Category table with the id and name attributes. The routes for it is automatically configured and you just need to type http://yourdomain/panel/Category/all in the browser and you will see a list of categories like this:


![List of Categories](https://raw.githubusercontent.com/serverfireteam/panel/master/public/img/all_categories_left.png)

### Add Button:
is automatically generated and is added to top left side of the list, by clicking on it you will be redirected to a the page with the following url for adding new entities to your tables.
http://yourdomain/panel/{nameOfModel}/all in this example http://yourdomain/panel/Category/edit