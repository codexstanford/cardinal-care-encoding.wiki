In the deployed CIA system, each coverage has a corresponding claim form. The claim form for the coverage is automatically generated based on its metadata. This page explains how the metadata is used to generate the claim forms, and the minimum metadata required to do so.

## Minimum metadata for a coverage
For each attribute which should appear as an input field on the claims page, the following should be included in the metadata:
- A fact of the form `attribute(<coverage_name>, <attribute_name>)`
    - This tells the system that this attribute should be input by the user.
    - Note that the order in which the input fields appear in the form is the same as the order in which the facts of this form appear in the metadata.
- A fact of the form `changestyle(<attribute_name>, <input_style_type>)`,
    - This tells the system which type of input field it should be. Input style type can be any of `selector`, `numberstyle`, `datestyle`, `timestyle`, `datestyle`, `checkboxfield`, `table`, or `menu`.
- If the input style type is `selector`, `checkboxfield`, `table`, or `menu`, include a fact of the form `codomain(<attribute_name>, <codomain_type>)`.
    - If the input style type is `table`, the codomain_type should be a new type made up by the encoder that corresponds to compound objects with the function constant for objects corresponding to rows of the table. (For an example, see the flu_vaccine_coverage metadata for `claim.2024_2025_flu_vaccine_history`.)
- If the input style type is `table`, include facts of the following forms to specify the table's structure:
    - `functional(<codomain_type>, <function_constant>)`
        - This identifies which function constant is used to construct values for the attribute with the specified codomain type
    - For each argument of the function, include facts of the form 
        - `attribute(<codomain_type>, <codomain_type>.<field_name>)`, where field_name will be the name of the table's column that corresponds to that argument of the function.
        - `changestyle(<codomain_type>.<field_name>, <input_style_type>)`, where input_style_type is any non-table input style type.
        - Note that the order of the columns in table is the order in which the facts of this type appear in the metadata.

## Additional Details

### Adding an input field
The system adds a field to the claim form for each attribute specified in the metadata.

The natural language name of the field is computed as the following:
- if the attribute name contains at least one ".", then the "." and all characters preceding it are removed
- the first character of the remaining string is capitalized
- any underscores in the name are converted into spaces

For example, consider a product `benefit_a` with the attribute `claim.claimant`. Adding `attribute(benefit_a, claim.claimant)` to the metadata will result in a claim form with the field "Claimant".


### Styling the input field
By default, a field added to a claim form allows free text input, and only allows entering a single value for the attribute. If you want the input to be something other than freeform text, or for the user to be able to enter multiple values for the attribute, you will need to specify "styles".


#### Number
For a number input field, add a metadata fact of the form `changestyle(<attribute_name>, numberstyle)`.

#### Time
For a time input field, add a metadata fact of the form `changestyle(<attribute_name>, timestyle)`.

We highly recommend doing this when the codomain of your attribute is "time", since it automatically enforces the Epilog-internal time format.

#### Date
For a date input field, add a metadata fact of the form `changestyle(<attribute_name>, datestyle)`.

We highly recommend doing this when the codomain of your attribute is "date", since it automatically enforces the Epilog-internal date format.

#### Dropdown
For a dropdown input field with a set of options to choose from, add the following metadata facts:
- `changestyle(<attribute_name>, selector)`
- `codomain(<attribute_name>, <codomain_type>)`

**Important for auto-populating the dropdown** 

For each option in your dropdown, specify its type in the world data with a fact of the form `type(<option_object>, <codomain_type>)`.

#### Table
Your input field should be a table when the codomain of your attribute is list of compound terms and you want multiple values for the attribute.

For a table input field, add the following metadata facts:
- `changestyle(<attribute_name>, table)`
- `codomain(<attribute_name>, <codomain_type>)`
- `functional(<codomain_type>, <function_constant>)`
    - where `<function_constant>` is a constructor constant, and `<codomain_type>` is a new class name that is implicitly the type of all compound terms that use the constructor constant.
- For each argument of the constructor, include facts of the form
    - `attribute(<codomain_type>, <codomain_type>.<field_name>)`
    - `changestyle(<codomain_type>.<field_name>, <input_style_type>)`, where input_style_type is any non-table input style type.

#### Checkbox list
Your input field should be a checkbox list when the codomain of your attribute is a list of constants and you want the user to be able to select multiple options from a list.

For a checkbox list, add the following metadata facts:
- `changestyle(<attribute_name>, checkboxfield)`
- `codomain(<attribute_name>, <codomain_type>)`

**Important for auto-populating the list**

For each option in your list, specify its type in the world data with a fact of the form `type(<option_object>, <codomain_type>)`.

An additional "None" option will be added to the list that is mutually exclusive with the rest of the options in the list.