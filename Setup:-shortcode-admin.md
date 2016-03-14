> Your Admin file must extend `WDS_Shortcode_Admin` in order to use all the fancy stuff we have.

## Required Methods

Since `WDS_Shortcode_Admin` is an abstracted class, you are required to setup the following methods in your sub-classes:
* js_button_data()
* fields()

### js_button_data()

Below is a sample config for the `js_button_data()` method of your admin class.
```php
/**
 * Sets up the button
 *
 * @return array
 */
function js_button_data() {
	return array(
		'qt_button_text' => __( 'Quick Tag Button Text', 'textdomain' ),
		'button_tooltip' => __( 'Visual Button Tooltip', 'textdomain' ), // Also title of the popup
		'icon'           => 'dashicons-slides',
		'include_close'  => true, // default false - if true, shortcode has closing tag
	);
}
```
**Defaults**   
These can be overwritten in your own `js_button_data()` method should you see the need.
* author - Used by TinyMCE
* authorurl - Used by TinyMCE
* infourl - Used by TinyMCE
* version - Version String
* l10ncancel - Cancel button text
* l10ninsert - Insert button text

**Additional Overrides**   
Below are some additional params you can specify should you see the need
* dialogClass - Change/add-to the popup classes
* modalHeight - Set the height of the modal - default `auto`
* width - Sets the width of the modal - default `500`

----------------------

### fields()
Example `fields()` method using CMB2 fields.
```php
/**
 * Adds fields to the button modal using CMB2
 *
 * @param $fields
 * @param $button_data
 *
 * @return array
 */
function fields( $fields, $button_data ) {
	$fields[] = array(
		'name' => __( 'Key Field', 'textdomain' ),
		'desc' => __( 'This is a description, catchy huh!', 'textdomain' ),
		'type' => 'text',
		'id'   => 'some_default_key',
	);

	$fields[] = array(
		'name' => __( 'Some Image', 'textdomain' ),
		'type' => 'file',
		'id'   => 'attachment_image',
	);

	return $fields;
}
```
Overall, there's nothing fancy going on with fields, it's how you would expect, just an array of CMB2 fields.