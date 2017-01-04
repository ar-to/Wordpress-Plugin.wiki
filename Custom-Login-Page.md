See [codex](https://codex.wordpress.org/Customizing_the_Login_Form), [wpmudev](https://premium.wpmudev.org/blog/customize-login-page/),[login_head()](https://codex.wordpress.org/Plugin_API/Action_Reference/login_head), [login_enqueue_scripts](https://developer.wordpress.org/reference/hooks/login_enqueue_scripts/) for more information. Customizing login page includes http://example.dev/wp-login.php and also when inside admin and logged out from another tab will pop up a login form. 

```php
/*add logo code to wordpress login - this to modify the FORCE LOGIN plugin */
function my_login_logo() {
    echo '<style type="text/css">
           .login h1 a { background-image: url('.get_stylesheet_directory_uri().'/images/logo.gif) !important;}
    </style>';
}
add_action('login_head','my_login_logo');
/* end logo code */

function my_custom_login() {
    echo '<style type="text/css">
      body.login {
      background-image: url('.plugin_dir_url(__FILE__).'images/login-bg.jpg) !important;
      background-repeat: no-repeat;
      background-attachment: fixed;
      background-position: center;
    }
  </style>';
}
add_action('login_head', 'my_custom_login');
/* change logo url */
function my_login_logo_url() {
    return home_url();
}
add_filter( 'login_headerurl', 'my_login_logo_url' );
/* logo url title on hover */
function my_login_logo_url_title() {
    return 'This is example.dev';
}
add_filter( 'login_headertitle', 'my_login_logo_url_title' );
```