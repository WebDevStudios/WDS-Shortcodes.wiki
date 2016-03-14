> Your file must extend WDS_Shortcodes

The main shortcode file is what determines the output of your shortcode.
## Required Items

### Methods
* shortcode()

### Properties
* $shortcode - _A string, the shortcode tag._
* $atts_defaults - _A key/value paired array of defaults._

## Basic Example
```php
/**
 * The Shortcode Tag
 * @var string
 */
public $shortcode = 'test';

/**
 * Default attributes applied tot he shortcode.
 * @var array
 */
public $atts_defaults = array(
	'some_default_key' => 'default value',
);

/**
 * Shortcode Output
 */
public function shortcode() {

	// Useful if the shortcode is a closable shortcode.
	// $this->content();

	$our_attribute_value = $this->att( 'some_default_key' );

	// Simple string concatination
	$output = '<div class="shortcode-test">';
	$output .= esc_attr( $our_attribute_value );
	$output .= '</div>';

	// Or you can get fancy with it.
	// NOTE: This overrides the previous variable set.
	$output = sprintf( '<div class="shortcode-test">%1$s</div>', esc_attr( $our_attribute_value ) );

	return $output;

}
```   


> **NOTE:** This should be inside of your shortcode class.

There are plenty of methods you can override for this specific shortcode as well.