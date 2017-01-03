See [Wpmudev](https://premium.wpmudev.org/blog/create-custom-wordpress-widget/), [developer.wordpress](https://developer.wordpress.org/themes/functionality/widgets/), [sidebar register $arg](https://codex.wordpress.org/Function_Reference/register_sidebar), [widget API](https://codex.wordpress.org/Widgets_API), [the_widget()](https://codex.wordpress.org/Function_Reference/the_widget)

I followed this tutorial](https://premium.wpmudev.org/blog/featured-content-widget/) and [Paulund](https://paulund.co.uk/add-upload-media-library-widgets) for this widget

A widget class is used to register and add methods to the widget and the `add_action()` hook is added after the class. A widget can be added inside the functions.php but is commonly added inside a plugin. In this case I add it to the basic-plugin.php I made for this repo

```php
class My_Widget extends WP_Widget {
 
    public function __construct() {
        // actual widget processes
    }
 
    public function widget( $args, $instance ) {
        // outputs the content of the widget
    }
 
    public function form( $instance ) {
        // outputs the options form in the admin
    }
 
    public function update( $new_instance, $old_instance ) {
        // processes widget options to be saved
    }
 
}
add_action( 'widgets_init', function() {
      register_widget( 'My_Widget' );
  });
```

There are a few ways to register the widget with `__construct()` method to show in WordPress admin under Appearances>Widget. The first widget will make the Widget option avaialble in admin. Here is one way

```php
/**
 * Adds My_Widget_Example widget.
 */
class My_Widget_Example extends WP_Widget {
  /**
  * To create the example widget all four methods will be
  * nested inside this single instance of the WP_Widget class.
  **/
  /**
   * Register widget with WordPress.
   */
    function __construct() {

        parent::__construct(
            'my-widget-id',  // Base ID
            'My Widget Name',   // Name
            array( 'description' => __( 'A Widget Description'), )//Args
        );
    }
  }
  add_action( 'widgets_init', function() {
      register_widget( 'My_Widget_Example' );
  });
```

Another way

```php
public function __construct() {
    $widget_options = array(
      'classname' => 'example_widget',
      'description' => 'This is an Example Widget',
    );
    parent::__construct( 'example_widget', 'Example Widget', $widget_options );
  }
```