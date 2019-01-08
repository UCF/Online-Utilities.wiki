The Online Utilities provides built-in compatibility for the plugins listed below.  The extensions or overrides provided by this plugin are also noted.

## Navigation
- [GravityForms](#gravityforms)
- [UCF Degree Custom Post Type](#ucf-degree-custom-post-type)
- [UCF Tuition and Fees Plugin](#ucf-tuition-and-fees-plugin)

-----

## [GravityForms](https://www.gravityforms.com/)

### Form configuration
The Online site uses GravityForms to take in information requests from students about degrees. Some degree- and campaign-related data is populated into these forms dynamically, based on certain fields that must be properly configured for each form that takes in degree info requests:

#### Forms that display a list of degree options
* Fields:
  * Degree (Rules: Required) - Drop Down Field
    * Under the appearance tab, set the 'Custom CSS Class' field to an [available degree filtering class](#manual-form-population).
    * Under the Advanced Tab, check 'Allow field to be dynamically populated' and set the parameter name to `degree`.
  * Contact Email (Rules: Not Required) - Email Field
    * Under the Advanced Tab, check 'Allow field to be dynamically populated' and set the parameter name to `contact_email`.
    * Under the Advanced Tab, set 'Visibility' to 'Admin Only'.
    * NOTE: this field's value will not populate correctly if the degree field value is not set, or is not a value that corresponds to an existing degree post!
  * Program Type (Rules: Not Required) - Hidden Field
    * Under the Advanced Tab, check 'Allow field to be dynamically populated' and set the parameter name to `program_type`.
    * NOTE: this field's value will not populate correctly if the degree field value is not set, or is not a value that corresponds to an existing degree post!
  * Degree Plan Code (Rules: Not Required) - Hidden Field
    * Under the Advanced Tab, check 'Allow field to be dynamically populated' and set the parameter name to `degree_code`.
    * NOTE: this field's value will not populate correctly if the degree field value is not set, or is not a value that corresponds to an existing degree post!
  * Degree SubPlan Code (Rules: Not Required) - Hidden Field
    * Under the Advanced Tab, check 'Allow field to be dynamically populated' and set the parameter name to `degree_subplan_code`.
    * NOTE: this field's value will not populate correctly if the degree field value is not set, or is not a value that corresponds to an existing degree post!

#### Forms for requesting information about a specific degree (no degree options to select from)
* Fields:
  * Degree
  	* If being used on a single degree template, create this field as a Drop Down Field.
  	  * Under the appearance tab, set the 'Custom CSS Class' field to `populate-degrees`.
  	  * Under the Advanced Tab, check 'Allow field to be dynamically populated' and set the parameter name to `degree`.
  	* If being used anywhere except a single degree template (e.g. on a landing page), create this field as a Hidden Field.
      * Under the Advanced Tab, set the 'Default Value' to match the title of the degree. The value must be an exact match of the corresponding degree post's title.
  * Contact Email (Rules: Not Required) - Email Field
    * Under the Advanced Tab, check 'Allow field to be dynamically populated' and set the parameter name to `contact_email`*.
    * Under the Advanced Tab, set 'Visibility' to 'Admin Only'.
    * *NOTE: this field's value will not populate correctly if the Degree field value is not set, or is not a value that corresponds to an existing degree post!  If a value for this field can't be derived from an existing degree's data, a 'Default Value' must be set, and the 'Parameter Name' must be changed to anything that is NOT `contact_email`.
  * Program Type (Rules: Not Required) - Hidden Field
    * Under the Advanced Tab, check 'Allow field to be dynamically populated' and set the parameter name to `program_type`*.
    * *NOTE: this field's value will not populate correctly if the Degree field value is not set, or is not a value that corresponds to an existing degree post!  If a value for this field can't be derived from an existing degree's data, a 'Default Value' must be set, and the 'Parameter Name' must be changed to anything that is NOT `program_type`.
  * Degree Plan Code (Rules: Not Required) - Hidden Field
    * Under the Advanced Tab, check 'Allow field to be dynamically populated' and set the parameter name to `degree_code`.
    * NOTE: this field's value will not populate correctly if the degree field value is not set, or is not a value that corresponds to an existing degree post!
  * Degree SubPlan Code (Rules: Not Required) - Hidden Field
    * Under the Advanced Tab, check 'Allow field to be dynamically populated' and set the parameter name to `degree_subplan_code`.
    * NOTE: this field's value will not populate correctly if the degree field value is not set, or is not a value that corresponds to an existing degree post!

#### Forms that gather analytics/campaign data
* Fields:
  * GA Source - Hidden Field
    * Under the Advanced Tab, check 'Allow field to be dynamically populated' and set the parameter name to `ga_source`.
  * GA Medium - Hidden Field
    * Under the Advanced Tab, check 'Allow field to be dynamically populated' and set the parameter name to `ga_medium`.
  * GA Campaign - Hidden Field
    * Under the Advanced Tab, check 'Allow field to be dynamically populated' and set the parameter name to `ga_campaign`.
  * GA Content - Hidden Field
    * Under the Advanced Tab, check 'Allow field to be dynamically populated' and set the parameter name to `ga_content`.
  * GA Term - Hidden Field
    * Under the Advanced Tab, check 'Allow field to be dynamically populated' and set the parameter name to `ga_term`.
* Settings
  * Confirmations
    * Confirmation Type: Page
      * Set the page to any page that uses the "Form Redirect Confirmation Page" page template
      * In the Redirect Query String field, pass in `category`, `action`, and `label` values using relevant form data to track successful form submission events

### Manual form population
This plugin provides several CSS classes which, when added to a dropdown field, will populate that input with the (published) degrees specified:

![populate-degrees class usage](img/gf-populate-degrees-class.png)

The following classes are available:
- `populate-degrees`: Populates the dropdown with a list of all degrees
- `populate-majors`: Lists all degrees with the `online-major` program type
- `populate-masters`: Lists all degrees with the `online-master` program type
- `populate-certificates`: Lists all degrees with the `online-certificate` program type
- `populate-doctorates`: Lists all degrees with the `online-doctorate` program type
- `populate-degrees--TAXNAME--TERMSLUG`: Lists all degrees filtered by the TAXNAME and TERMSLUG provided.

  Examples:
  - `populate-degrees--post_tag--my-tag`: List all degrees with the tag "My tag" (slug `my-tag`)
  - `populate-degrees--colleges--college-of-medicine`: List all degrees under the College of Medicine
  - `populate-degrees--career_paths--my-career-path`: List all degrees with the career path "My career path" (slug `my-career-path`)
  - `populate-degrees--interests--my-interest`: List all degrees with the interest "My interest" (slug `my-interest`)

Note: combining any of these filter classes is not currently supported.  To create advanced filtering options, we recommend creating a custom tag, career path, or area of interest, and using it to filter degrees by using a custom filter class, e.g. `.populate-degrees--interests--my-interest`

### Automated form population
This plugin is configured to populate degree dropdowns on specific pages, given the following scenario:
- The form included on the page (in the page header or otherwise) has a dropdown field included in it,
- That dropdown field has a [CSS class assigned to it](#manual-form-population) that starts with `populate-` (e.g. `populate-degrees`).

Assuming the above criteria are met, the following pages will have unique degree dropdown filters applied to them:
- Online Bachelors (page slug `bachelors`): Lists all degrees with the `online-major` program type
- Online Masters (page slug `masters`): Lists all degrees with the `online-master` program type
- Online Graduate Certificates (page slug `certificates`): Lists all degrees with the `online-certificate` program type
- Online Doctorates (page slug `doctorates`): Lists all degrees with the `online-doctorate` program type

### Automatic selected degree option
On single degree profiles that include a info request form with a degree dropdown, the degree dropdown's value will be automatically populated with the current degree.

### Field-to-field value mapping
This plugin includes extra logic that allows an input's value to be filled in dynamically from another input's value.

Usage:
1. Enable "Allow field to be populated dynamically" option on the field which should be populated.
2. In the "Parameter Name" input, enter the merge tag (or merge tags) of the field whose value should be populated into this field.

Example:  (the hidden field's value will be populated with Field 4 and Field 5's values)

![](img/map-merge-tag.png)

### Other
- This plugin adds a privacy policy link underneath all forms.
- Page jumping when navigating multi-page forms has been disabled.

## [UCF Degree Custom Post Type](https://github.com/UCF/UCF-Degree-CPT-Plugin)

### Program types
This plugin (and the Online Child Theme) expect the following `program_types` to exist for categorizing Online degrees:
- Online Bachelor (`online-major`)
- Online Master (`online-master`)
- Online Certificate (`online-certificate`)
- Online Doctorate (`online-doctorate`)

No other program types are supported.

Individual program types can be assigned an "alias", in cases where you may need to list a group of degrees by a friendlier group name, e.g. a "Majors" alias, vs "Online Bachelor" program type name.


## [UCF Tuition and Fees Plugin](https://github.com/UCF/UCF-Tuition-Fees-Plugin)
This plugin includes overrides to the Tuition and Fees plugin to override what program types match against Online's unique fee schedule codes (because Online uses a non-standard set of program types).
