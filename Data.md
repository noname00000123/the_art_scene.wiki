# Development Goals

## Understanding Spree

### Data Structure
![Spree Schema Visualisation](https://github.com/noname00000123/theartscene/blob/master/spree_schema_visualisation.jpg)
-- Visualisation generated with [Rails ERD](http://voormedia.github.io/rails-erd/)

#### Orders

#### Taxation
Applicable taxes are determined by Shipping Address, an instance of Spree::Address which belongs to an instance of Spree::State and/or Spree::Country. GST is applied automatically when shipping within Australia, and excluded from Orders shipped internationally.

Order has_one Tax Zone

## Extending Spree
Extensions https://spreecommerce.com/blog/category/developer_resources

## Managing Multiple Stores
https://github.com/spree-contrib/spree-multi-domain

## Building and managing Product Inventory
> **Will Spree adequately describe and merchandise the Art Scene inventory?** 

There is a wide variance of products within the Art Scene inventory. A frame may be described as having a mold, glazing, matting and dimensions appropriate to each of these variant properties. A tube of paint is relatively simple, having colour, volume, branding etc. How does the Spree accommodate these *variants*?

#### Understanding the Spree::Product model
Products represent an entity for sale in a Store, [described here](https://github.com/spree/spree/blob/master/core/app/models/spree/product.rb)
Products variations are defined as **Spree::Variants**

[Spree::Product](./db/schema.rb:437) properties include. These properties are applicable to all Variants of a Product.

```ruby

    t.string   "name",                 default: "",   null: false
    t.text     "description"
    t.datetime "available_on"
    t.datetime "deleted_at"
    t.string   "slug"
    t.text     "meta_description"
    t.string   "meta_keywords"
    t.integer  "tax_category_id"
    t.integer  "shipping_category_id"
    t.datetime "created_at",                          null: false
    t.datetime "updated_at",                          null: false
    t.boolean  "promotionable",        default: true
    t.string   "meta_title"

```
    
[Spree::Variant](./db/schema.rb:1047) properties include.

```ruby

    t.string   "sku",                                        default: "",    null: false
    t.decimal  "weight",            precision: 8,  scale: 2, default: 0.0
    t.decimal  "height",            precision: 8,  scale: 2
    t.decimal  "width",             precision: 8,  scale: 2
    t.decimal  "depth",             precision: 8,  scale: 2
    t.datetime "deleted_at"
    t.boolean  "is_master",                                  default: false
    t.integer  "product_id"
    t.decimal  "cost_price",        precision: 10, scale: 2
    t.integer  "position"
    t.string   "cost_currency"
    t.boolean  "track_inventory",                            default: true
    t.integer  "tax_category_id"
    t.datetime "updated_at"
    t.integer  "stock_items_count",                          default: 0,     null: false
    
``` 

- Every product has one **master variant**, price, SKU, and size and dimensions are all delegated to the master variant.
- The master variant does not have option values associated with it.
- Contains on_hand inventory levels only when there are no variants for the product.
- All variants can access the product properties directly (via reverse delegation).
- Inventory units are tied to Variant.
- The master variant can have inventory units, but not option values.
- All other variants have option values and may have inventory units.
- Sum of on_hand each variant's inventory level determine "on_hand" level for the product.

____

### Data Restructure: Matching the Spree Schema
> How do we populate the Spree database with the Art Scene's existing inventory data

#### How? 
> Out of the box **administrators** are able to *create*, *edit* and *delete* single products via the admin interface. Great... for the first 10 SKUs... the remaining 29,990 be damned. **Give me a batch job please!**

At present, the dataset is maintained and stored in a Spreadsheet and made portable via CSV. 

> How to transform the current data structure so that it gels with the Spree schema?

- **Manually edit column headers** 

    **Issue:** Admin may want to preserve current format. Why? Perhaps other database rely on the current schema.
    
    **Solutions:**
    - splinter a second spreadsheet to match the Spree schema
    - transform column headers on import
    
> Queue [**Datashift**](https://github.com/autotelik/datashift). Datashift provides **import/export** facilities to shift data between [ActiveRecord](http://guides.rubyonrails.org/active_record_querying.html) databases/applications and Spreadsheets/CSV
  OR https://github.com/mespina/spree_importer
  OR https://github.com/jumph4x/spree-batch-products/tree/3-0-stable
  
http://blog.tworedkites.com/2014/04/spree-and-using-integration-specs-to.html

##### Using Datashift
Ensure *.thor file exists in root directory.

~~~ruby
require 'datashift'
require 'datashift_spree'

DataShift::load_commands
# 6/7/15 As per [commit 3885e370092c3ef5c11f1740da69233820b2d3d9](https://github.com/autotelik/datashift_spree/blob/master/README.markdown) 
# Class is now SpreeEcom, not SpreeHelper
DataShift::SpreeEcom::load_commands
~~~

The datashift extension includes a number of spreadsheets to match the Spree schema. To generate a template execute this command from the terminal ~~~ bundle exec thor datashift:generate:excel -m <model> -r <file>.xls --remove-rails ~~~

For combined Spree::Product and Spree::Variant schemas
~~~
bundle exec thor datashift:generate:excel -m Spree::Product -r spree_product_template.xls -a --remove-rails
~~~

> Ensure CSV data is properly delimited for import
**Field delimiter:**    ',' 
**Text delimiter:**     '"'

> NOTE: bundler install didn't get the latest version from git. Brought down 0.5.0 rather than 0.6.0. Dependency mismatched. Breaking change. [See git issue](https://github.com/bundler/bundler/issues/2204) 6/7/15 3AM Successful migration

```


##### Using Spree's REST API

###### Making an API call
Spree Administrators are granted an API Key, it is stored [here](/admin/users/[Spree::User[:id]]/edit)
Calls to the API are formed as per below example. Replace "ADMINISTRATOR_API_KEY" with your key.

~~~curl
$ curl --header "X-Spree-Token: ADMINSTRATOR_API_KEY" http://example.com/api/products.json
~~~

Or, pass token to URI query parameter

~~~curl
$ curl http://example.com/api/products.json?token=YOUR_KEY_HERE
~~~

May prove be a more elegant solution than 'datashift_spree' extension.

[Darwin](https://github.com/darwin/csv2json) converts csv to json. With appropriately formed spreadsheet, generate JSON and upload via API.
or Node.js [csvtojson](https://github.com/Keyang/node-csvtojson)

> Issue: We risk invalid data uploads without datashift_spree's inbuilt data validation.

https://guides.spreecommerce.com/developer/migration.html

http://stackoverflow.com/questions/1325865/what-is-the-standard-way-to-dump-db-to-yml-fixtures-in-rails
```ruby 
namespace :db do
  namespace :fixtures do    
    desc 'Create YAML test fixtures from data in an existing database.  
    Defaults to development database.  Specify RAILS_ENV=production on command line to override.'
    task :dump => :environment do
      sql  = "SELECT * FROM %s"
      skip_tables = ["schema_migrations"]
      ActiveRecord::Base.establish_connection(Rails.env)
      (ActiveRecord::Base.connection.tables - skip_tables).each do |table_name|
        i = "000"
        File.open("#{Rails.root}/test/fixtures/#{table_name}.yml.new", 'w') do |file|
          data = ActiveRecord::Base.connection.select_all(sql % table_name)
          file.write data.inject({}) { |hash, record|
            hash["#{table_name}_#{i.succ!}"] = record
            hash
          }.to_yaml
        end
      end
    end
  end
end
```
##### Alternatives to Datashift
Write CLI to communicate with Spree's [**REST API**](https://guides.spreecommerce.com/api/)

- [API Documentation: Products (official)](https://guides.spreecommerce.com/api/products.html)
- [Usage examples](https://github.com/radar/spree_api_examples/blob/b962e0bf4eda71bc0dde50b0328b04af6feceb66/examples/images/product_image_creation.rb)
- [More examples](https://gist.github.com/jcowhigjr/4021246)

____

**Alternate extensions** seem inactive, last Git commits go back years, presuming they're redundant or restricted to earlier versions of Spree. **Have not tested**.

- [Spree Importer](https://github.com/ginlane/spree_importer)
- [Spree Editor](https://github.com/spree-contrib/spree_editor)
    
