# Type hints for recordsets

## Use imported model class definition
![image](https://github.com/odoo-ide/pycharm-odoo/assets/11208291/93689ecc-72b0-46dd-9fea-aa0f8a9778b7)
This is the recommended way to do it. When you use a model class definition (origin or inheritances) to specify type for a object, the Odoo plugin will infer it as the corresponding Odoo model instead of just the class definition. This means all inheritance features will be taken into account for the type. You can also use this to specify type in [docstrings](https://www.jetbrains.com/help/pycharm/using-docstrings-to-specify-types.html) and [comments](https://www.jetbrains.com/help/pycharm/type-hinting-in-product.html).

## Use the magic `odoo.model.*`
![image](https://github.com/odoo-ide/pycharm-odoo/assets/11208291/6ba990c3-89c0-46a7-b23d-90967c63eacd)
If you feel too lazy to import a class and use it for type hint, you can use the magic alias `odoo.model.*`. For example, `odoo.model.res_partner` would be understood as the model `res.partner`. Because the `odoo.model.*` doesn't exist at runtime, you must put it in a string if using the annotation syntax as the above screenshot. For docstrings and comments, you can use it without enclosing it in quotes.

## Use model name directly
![image](https://github.com/odoo-ide/pycharm-odoo/assets/11208291/f5037ddb-8afd-44e7-a795-4dba8bc4e604)
If your type hint is just a simple model name, you can use the model name directly. This only applies for type hints in docstrings and comments.

***

# Type hints for recordset dict values

As you know, it's common in Odoo to create specific methods for preparing data before creating or updating recordsets. If IDEs can know about the model for which you are preparing data, it will provide code completion and navigation for fields, it will also warn if a field does not exist so you can quickly fix it.

## Use `Annotated` in conjunction with the magic `odoo.values.*`
![image](https://github.com/odoo-ide/pycharm-odoo/assets/11208291/f3550e9f-6d85-43ec-a1ba-e9396c71dd9c)
If you are using Python >= 3.9 then this syntax is recommended because for unsupported IDEs, this syntax will be treated like the normal dict type. You can learn more about Annotated [here](https://docs.python.org/3/library/typing.html#typing.Annotated).

## Use the magic `odoo.values.*` directly
![image](https://github.com/odoo-ide/pycharm-odoo/assets/11208291/51a646e4-daef-49b7-89e2-5bcf2fd57877)
This syntax is more concise but currently it only works for PyCharm with the Odoo plugin. Unsupported IDEs will be confused and may treat it as unknown type.

## Examples

**Code completion in values declaration:**
![image](https://github.com/odoo-ide/pycharm-odoo/assets/11208291/394e5f36-41f0-449b-bff0-ddfe10d72c00)

**Code completion in updating values:**
![image](https://github.com/odoo-ide/pycharm-odoo/assets/11208291/8cfdbafb-ea97-4588-b2d3-da4a66f74a7b)

**Code completion in return expression:**
![image](https://github.com/odoo-ide/pycharm-odoo/assets/11208291/f60bd32c-3bb7-4c95-b98a-ed84e65c37c2)


