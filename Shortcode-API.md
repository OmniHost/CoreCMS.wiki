This is a simple set of functions for creating macro codes for use in post content. For instance, the following shortcode (in the post/page content) would add a photo gallery into the page:

    [gallery]

This enables plugin developers to create special kinds of content (e.g. forms, content generators) that users can attach to certain pages by adding the corresponding shortcode into the page text.

The Shortcode API makes it easy to create shortcodes that support attributes like this:

    [gallery banner_id="1"]

The API handles all the tricky parsing, eliminating the need for writing a custom regular expression for each shortcode. Helper functions are included for setting and fetching default attributes. The API supports both self-closing and enclosing shortcodes.

As a quick start for those in a hurry, here's a minimal example of the PHP code required to create a shortcode:

    //[foobar]
    function foobar_func( $atts, $inner = '' ){
	return "foo and bar";
    }
    add_shortcode( 'foobar', 'foobar_func' );

This will create [foobar] shortcode that returns as: foo and bar

With attributes:

    // [bartag foo="foo-value"]
    function bartag_func( $atts ) {
    $a = \Core\Shortcode::shortcodeAtts( array(
        'foo' => 'something',
        'bar' => 'something else',
    ), $atts );

    return "foo = {$a['foo']}";
    }
    add_shortcode( 'bartag', 'bartag_func' );

This creates a "[bartag]" shortcode that supports two attributes: ["foo" and "bar"]. Both attributes are optional and will take on default options [foo="something" bar="something else"] if they are not provided. The shortcode will return as foo = {the value of the foo attribute}.

In order to make plugins uniform we have a base class available to assist with the shortcode definitions, taking the above example:

    class Plugin_Foo extends \Core\Plugin {
    
    public function init() {
        add_shortcode( 'bartag', array($this,'bartag') );
    }

    public function bartag($atts, $content, $tag){
      $this->parseAttributes( array(
        'foo' => 'something',
        'bar' => 'something else',
    ), $atts );
      return "foo = " .  $this->attribute('foo');
    }


    }


Three parameters are passed to the shortcode callback function. You can choose to use any number of them including none of them.

$atts - an associative array of attributes, or an empty string if no attributes are given
$content - the enclosed content (if the shortcode is used in its enclosing form)
$tag - the shortcode tag, useful for shared callback functions
