To have a CRUD page for your model, you have to do the following steps,
### Create Model

Firstly need to create a model which extends from eloquent, add a field call it $table to it.
Example:

`class Category extends Eloquent {    `  <br />
     `protected $table = 'category';` <br />
`}`
