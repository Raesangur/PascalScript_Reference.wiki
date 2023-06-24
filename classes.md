Classes are named objects that regroup data and ways to access and edit the data in a single package. In PascalScript, every object, from functions to types to variables, has an underlying class.

## Syntax
<details open>
    <summary> Detailed Syntax </summary>

- <b><a name="class_definition"> class_definition: </a></b>
    > <sup><sub>(optional)</sub></sup> [*class_attributes*](#class_attributes) <br>
    > <sup><sub>(optional)</sub></sup> [*class_template_decl*](#class_template_decl) <br>
    > <sup><sub>(optional)</sub></sup> [*class_access_specifiers*](#class_access_specifiers) `class` *class_name*: {[*class_body*](#class_body))}

- <b><a name="class_attributes"> class_attributes: </a></b>
    - See [Class Attributes](#attributes).
    - Any of:
        - `#weak`
        - `#virtual`
        - `#singleton`
        - `#inherits`
        - `#partial`
        - Any other general [attribute](https://github.com/Raesangur/PascalScript_Ideas/wiki/attribute).

- <b><a name="class_template_decl"> class_template_decl: </a></b>
    - See [Templates](https://github.com/Raesangur/PascalScript_Ideas/wiki/templates).
    > `#template`<[*template_parameter_list*](#template_parameter_list)> <br>
    > <sup><sub>(optional)</sub></sup> `#valid_if`([*template_constraint*](#template_constraint) <sup><sub>(optional)</sub></sup>, [*template_constraint_message*](#template_constraint_message))

- <b><a name="class_access_specifier"> class_access_specifier: </a></b>
    - See [Access Specifiers](#access-specifiers)
    - One of:
        - `public`
        - `protected`
        - `private`

- <b><a name="template_parameter_list"> template_parameter_list: </a></b>
    - One or more comma-separated list of named [*template_parameter*](#template parameter) declarators.

- <b><a name="template parameter"> template parameter: </a></b>
    - A template parameter can be either a type-specific template parameter, or a value-specific template parameter:
        > `type` [*template_parameter_name*](#template_parameter_name) <sup><sub>(optional)</sub></sup> = [*template_parameter_initializer*](#template_parameter_initializer)
        - OR
        > type [*template_parameter_name*](#template_parameter_name) <sup><sub>(optional)</sub></sup> = [*template_parameter_initializer*](#template_parameter_initializer)

- <b><a name="template_constraint"> template_constraint: </a></b>
    - A compile-time boolean expression, using the values and/or types from the template parameter lists. 
    - If the boolean expression resolves to `false`, an error is produced and the [*template_constraint_message*](#template_constraint_message) is displayed if provided.

- <b><a name="template_constraint_message"> template_constraint_message: </a></b>
    - A compile-time string literal to be displayed to the programmer if the [*template_constraint*](#template_constraint) expression was to resolve to `false`.

- <b><a name="template_parameter_name"> template_parameter_name: </a></b>
    - Variable name declarator

- <b><a name="template_parameter_initializer"> template_parameter_initializer: </a></b>
    - A default value or type to be assigned to [*template_parameter_name*](#template_parameter_name) if none is provided.
    - If the associated [*template_parameter_name*](#template_parameter_name) is a type-specific template, needs to be a type.
    ```c
    std.type_traits.is_type(template_parameter_initializer) == true
    ```
    - If the associated [*template_parameter_name*](#template_parameter_name) is a value-specific template, needs to be of the same type as [*template_parameter_name*](#template_parameter_name).
    ```c
    template_parameter_name.type() == template_parameter_initializer.type()
    ```

- <b><a name="class_body"> class_body: </a></b>
    - Contains a list of access specifier sections, method definitions and properties.
    - <sup><sub>(1 ... n)</sub></sup> [*class_member*](#class_member)

- <b><a name="class_member"> class_member: </a></b>
    - One of:
        - [*class_access_specifier*](#class_access_specifier):
        - [*class_method*](#class_method)
        - [*class_property*](#class_property)
        - [*other declarative statement*]

- <b><a name="class_method"> class_method: </a></b>
    - One of:
        - [*class_constructor*](#class_constructor)
        - [*function*](https://github.com/Raesangur/PascalScript_Reference/wiki/function/)

- <b><a name="class_property"> class_property: </a></b>
    > [*variable definition*](todo) <sup><sub>(optional)</sub></sup> [*managed_property_definition*](#managed_property_definition)

- <b><a name="managed_property_definition"> managed_property_definition: </a></b>
    > {<sup><sub>(0 ... n)</sub></sup> [*managed_property_method*](#managed_property_method)}

- <b><a name="managed_property_method"> managed_property_method: </a></b>
    - One of:
        - [*managed_property_setter*](#managed_property_setter)
        - [*managed_property_getter*](#managed_property_getter)
- <b><a name="managed_property_setter"> managed_property_setter: </a></b>
    - TODO

- <b><a name="managed_property_getter"> managed_property_getter </a></b>
    - TODO

</details>
<br>

### Examples
<b><a name="example-1"> Example 1 </a></b>

# TODO EXAMPLES