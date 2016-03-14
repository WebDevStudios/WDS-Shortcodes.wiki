## Setting up shortcode-admin

> Your Admin file must extend `WDS_Shortcode_Admin` in order to use all the fancy stuff we have.

### Required Methods

Since `WDS_Shortcode_Admin` is an abstracted class, you are required to setup the following methods in your sub-classes:
* js_button_data()
* fields()

#### js_button_data()

```php
/**
 * Sets up the button
 *
 * @return array
 */
function js_button_data() {
	return array(
		'qt_button_text' => __( 'Quick Tag Button Text', 'textdomain' ),
		'button_tooltip' => __( 'Visual Button Tooltip', 'textdomain' ),
		'icon'           => 'dashicons-slides',
		// 'include_close'  => true,
	);
}
```