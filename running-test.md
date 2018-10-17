
#### What are been testing?
- Validations
- Actions
- Render
- Routes
- Roles
***
Models
***
`docker-compose run web rspec spec/models/customer_spec.rb`

`docker-compose run web rspec spec/models/category_spec.rb`

`docker-compose run web rspec spec/models/table_spec.rb`

***
Controllers
***
`docker-compose run web rspec spec/controllers/categories_controller_spec.rb`

`docker-compose run web rspec spec/controllers/customers_controller_spec.rb`

`docker-compose run web rspec spec/controllers/homepage_controller_spec.rb`

`docker-compose run web rspec spec/controllers/tables_controller_spec.rb`

***
Views
***
`docker-compose run web rspec spec/views/categories/index.html.erb_spec.rb`

`docker-compose run web rspec spec/views/customers/index.html.erb_spec.rb`

`docker-compose run web rspec spec/views/homepage/index.html.erb_spec.rb`

`docker-compose run web rspec spec/views/tables/index.html.erb_spec.rb`

***
Routes
***
`docker-compose run web rspec spec/routing/categories_routing_spec.rb`

`docker-compose run web rspec spec/routing/customers_routing_spec.rb`

`docker-compose run web rspec spec/routing/tables_routing_spec.rb`

***
Helpers
***

