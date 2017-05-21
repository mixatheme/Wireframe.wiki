NOTE: THIS WIKI PAGE WAS WRITTEN WAY BACK IN 2015 FORE WIREFRAME ALPHA. WE ARE CURRENTLY IN THE PROCESS OF UPDATING THESE DOCS HOPEFULLY FOR A JUNE 2017 RELEASE. THANK YOU FOR YOUR PATIENCE.

# Class Reference

#### Base Classes
1. [Theme](https://github.com/mixatheme/Wireframe/wiki/Wireframe-Classes#theme-class)
2. [Container](https://github.com/mixatheme/Wireframe/wiki/Wireframe-Classes#container-class)

#### Dependency Classes
1. [Language](https://github.com/mixatheme/Wireframe/wiki/Wireframe-Classes#language-class)
2. [Features](https://github.com/mixatheme/Wireframe/wiki/Wireframe-Classes#features-class)
3. [Enqueue](https://github.com/mixatheme/Wireframe/wiki/Wireframe-Classes#enqueue-class)
4. [Widgets](https://github.com/mixatheme/Wireframe/wiki/Wireframe-Classes#widgets-class)
5. [Navigation](https://github.com/mixatheme/Wireframe/wiki/Wireframe-Classes#navigation-class)

#### Module Classes
1. [Walker](https://github.com/mixatheme/Wireframe/wiki/Wireframe-Classes#walker-class)
2. [Editor](https://github.com/mixatheme/Wireframe/wiki/Wireframe-Classes#editor-class)
3. [Customizer](https://github.com/mixatheme/Wireframe/wiki/Wireframe-Classes#customizer-class)
4. [Debug](https://github.com/mixatheme/Wireframe/wiki/Wireframe-Classes#debug-class)

---

## ![MIXA Logo](https://avatars3.githubusercontent.com/u/16634291?v=3&s=20) Base Classes


### :ramen: Theme class
Base class for theme objects in Wireframe. Note the [`final`](http://php.net/manual/en/language.oop5.final.php) keyword is used so Theme methods are not overwritten. This file was added Wireframe since version 1.0.0.

**Variables:** 

1. `$_language`
2. `$_features`
3. `$_enqueue`
4. `$_navigation`
5. `$_widgets`
6. `$_customizer`
 
**Methods:**

1. [construct()](https://github.com/mixatheme/Wireframe/wiki/Wireframe-Classes#construct) - Description goes here.
2. [language()](https://github.com/mixatheme/Wireframe/wiki/Wireframe-Classes#language) - Description goes here.
3. [features()](https://github.com/mixatheme/Wireframe/wiki/Wireframe-Classes#features) - Description goes here.
4. [enqueue()](https://github.com/mixatheme/Wireframe/wiki/Wireframe-Classes#enqueue) - Description goes here.
5. [navigation()](https://github.com/mixatheme/Wireframe/wiki/Wireframe-Classes#navigation) - Description goes here.
6. [widgets()](https://github.com/mixatheme/Wireframe/wiki/Wireframe-Classes#widgets) - Description goes here.
7. [customizer()](https://github.com/mixatheme/Wireframe/wiki/Wireframe-Classes#customizer) - Description goes here.

_The Theme object cannot be extended:_
```php
final class Theme {
  // Code...
}
```

_Most Wireframe member variables should be private:_
```php
/**
 * @access private
 * @var    array $_features
 */
$_features = array();
```

💡 **TIP:** Use an underscore for private variables and methods.

##### construct()
```php
public function __construct( Language $language = null, Features $features = null, Enqueue $enqueue = null, Navigation $navigation = null, Widgets $widgets = null, Editor $editor = null, Customizer $customizer = null ) {

	$this->_language   = $language;
	$this->_features   = $features;
	$this->_enqueue    = $enqueue;
	$this->_navigation = $navigation;
	$this->_widgets    = $widgets;
	$this->_editor     = $editor;
	$this->_customizer = $customizer;
}
```

##### language()
```php
public function language() {
	return $this->_language;
}
```

##### features()
```php
public function features() {
	return $this->_features;
}	
```

##### enqueue()
```php
public function enqueue() {
	return $this->_enqueue;
}
```

##### navigation()
```php
public function navigation() {
	return $this->_navigation;
}		
```

##### widgets()
```php
public function widgets() {
	return $this->_widgets;
}
```

##### customizer()
```php
public function customizer() {
	return $this->_customizer;
}
```

**Dependencies**

1. [Class](https://github.com/mixatheme/Wireframe/wiki/Wireframe-Classes)
2. [Filename](https://github.com/mixatheme/Wireframe/wiki/Wireframe-Classes)

**Source:**

* 📁  `WireframeDev/classes/Defaults.php`
* :octocat: [Master branch](https://github.com/mixatheme/Wireframe/blog/master/WireframeDev/classes/Defaults.php)

[Top](https://github.com/mixatheme/Wireframe/wiki/Wireframe-Classes)

---

## :ramen: Container class
This file was added Wireframe since version 1.0.0.

**Variables:** 

1. `$_var1`
2. `$_var2`
 
**Methods:**

1. [method_one()](https://github.com/mixatheme/Wireframe/wiki/Wireframe-Classes#method_one) - Description goes here.
2. [method_two()](https://github.com/mixatheme/Wireframe/wiki/Wireframe-Classes#method_two) - Description goes here.

##### method_one()
```php
Code...
```

##### method_two()
```php
Code...
```

**Dependencies**

1. [Class](https://github.com/mixatheme/Wireframe/wiki/Wireframe-Classes)
2. [Filename](https://github.com/mixatheme/Wireframe/wiki/Wireframe-Classes)

**Source:**

* 📁  `WireframeDev/classes/Widgets.php`
* :octocat: [Master branch](https://github.com/mixatheme/Wireframe/blog/master/WireframeDev/classes/Widgets.php)

[Top](https://github.com/mixatheme/Wireframe/wiki/Wireframe-Classes)

---

## ![MIXA Logo](https://avatars3.githubusercontent.com/u/16634291?v=3&s=20) Dependency Classes

<br>

### :ramen: Enqueue class
Dependency class for styles & scripts. This file was added Wireframe since version 1.0.0.

**Variables:** 

1. `$_css_path`
2. `$_js_path`
3. `$_prefix`
4. `$_css`
5. `$_js`

**Methods:**

1. [construct()](https://github.com/mixatheme/Wireframe/wiki/Wireframe-Classes#construct) - Description goes here.
2. [css()](https://github.com/mixatheme/Wireframe/wiki/Wireframe-Classes#css) - Description goes here.
3. [js()](https://github.com/mixatheme/Wireframe/wiki/Wireframe-Classes#js) - Description goes here.
4. [comment_reply()](https://github.com/mixatheme/Wireframe/wiki/Wireframe-Classes#comment_reply) - Description goes here.

##### construct()
```php
public function __construct( $config ) {
	$this->_stylecss = $config['stylecss'];
	$this->_comments = $config['comments'];
	$this->_media    = $config['media'];
	$this->_css_path = $config['css_path'];
	$this->_js_path  = $config['js_path'];
	$this->_prefix   = $config['prefix'];
	$this->_styles   = $config['styles'];
	$this->_scripts  = $config['scripts'];
	$this->_localize = $config['localize'];
}
```

##### css()
```php
// Code...
```

##### js()
```php
// Code...
```

##### comment_reply()
```php
public function comment_reply() {
	if ( is_singular() && comments_open() && get_option( 'thread_comments' ) ) {
		wp_enqueue_script( 'comment-reply' );
	}
}
```

**Dependencies**

1. [functions.php](https://github.com/mixatheme/Wireframe/wiki/Wireframe-Classes) - Uses constants.
2. [mixa_version()](https://github.com/mixatheme/Wireframe/wiki/Wireframe-Classes) - Conditional versioning checks if WP_DEBUG is true, else use param.

**Source:**

* 📁  `WireframeDev/classes/Enqueue.php`
* :octocat: [Master branch](https://github.com/mixatheme/Wireframe/blog/master/WireframeDev/classes/Enqueue.php)

[Top](https://github.com/mixatheme/Wireframe/wiki/Wireframe-Classes)

---

## :ramen: Features class
This class sets up Wireframe's theme supports. This file was added Wireframe since version 1.0.0.

**Variables:** 

1. `$_post_formats`
2. `$_post_thumbnails`
3. `$_post_thumbnails_width`
4. `$_post_thumbnails_height`
5. `$_custom_header`
6. `$_custom_background`
7. `$_custom_logo`
8. `$_automatic_feed_links`
9. `$_html5`
10. `$_title_tag`
11. `$_editor_style`
12. `$_nav_menus`
13. `$_content_width`
14. `$_selective_refresh`
 
**Methods:**

1. [construct()](https://github.com/mixatheme/Wireframe/wiki/Wireframe-Classes#construct) - Description goes here.
2. [post_formats()](https://github.com/mixatheme/Wireframe/wiki/Wireframe-Classes#post_formats) - Description goes here.

##### construct()
```php
public function __construct( $config ) {
	$this->_custom_header        = $config['custom_header'];
	$this->_content_width        = $config['content_width'];
	$this->_post_thumbnails      = $config['post_thumbnails'];
	$this->_post_thumbnails_size = $config['post_thumbnails_size'];
	$this->_feed_links           = $config['feed_links'];
	$this->_nav_menus            = $config['nav_menus'];
	$this->_post_formats         = $config['post_formats'];
	$this->_custom_background    = $config['custom_background'];
	$this->_html5                = $config['html5'];
	$this->_title_tag            = $config['title_tag'];
	$this->_custom_logo          = $config['custom_logo'];
	$this->_selective_refresh    = $config['selective_refresh'];
}
```

##### post_formats()
```php
public function post_formats() {
	wireframe_boolean_theme_support( 'post-formats', $this->_post_formats );
}
```

**Dependencies**

1. [Class](https://github.com/mixatheme/Wireframe/wiki/Wireframe-Classes)
2. [Filename](https://github.com/mixatheme/Wireframe/wiki/Wireframe-Classes)

**Source:**

* 📁  `WireframeDev/classes/Features.php`
* :octocat: [Master branch](https://github.com/mixatheme/Wireframe/blog/master/WireframeDev/classes/Features.php)

---
## Widgets class
This class registers Wireframe's default widgets. This file was added Wireframe since version 1.0.0.

**Variables:** 

1. `$_var1`
2. `$_var2`
 
**Methods:**

1. [method_one()](https://github.com/mixatheme/Wireframe/wiki/Wireframe-Classes#method_one) - Description goes here.
2. [method_two()](https://github.com/mixatheme/Wireframe/wiki/Wireframe-Classes#method_two) - Description goes here.

##### method_one()
```php
Code...
```

##### method_two()
```php
Code...
```

**Dependencies**

1. [Class](https://github.com/mixatheme/Wireframe/wiki/Wireframe-Classes)
2. [Filename](https://github.com/mixatheme/Wireframe/wiki/Wireframe-Classes)

**Source:**

* 📁  `WireframeDev/classes/Widgets.php`
* :octocat: [Master branch](https://github.com/mixatheme/Wireframe/blog/master/WireframeDev/classes/Widgets.php)

[Top](https://github.com/mixatheme/Wireframe/wiki/Wireframe-Classes)

---

## ![MIXA Logo](https://avatars3.githubusercontent.com/u/16634291?v=3&s=20) Module Classes

### :ramen: Walker class
This class registers Wireframe's custom Walker for Nav Menus. This file was added Wireframe since version 1.0.0.

**Variables:** 

1. `$_var1`
2. `$_var2`
 
**Methods:**

1. [method_one()](https://github.com/mixatheme/Wireframe/wiki/Wireframe-Classes#method_one) - Description goes here.
2. [method_two()](https://github.com/mixatheme/Wireframe/wiki/Wireframe-Classes#method_two) - Description goes here.

##### method_one()
```php
Code...
```

##### method_two()
```php
Code...
```

**Dependencies**

1. [Class](https://github.com/mixatheme/Wireframe/wiki/Wireframe-Classes)
2. [Filename](https://github.com/mixatheme/Wireframe/wiki/Wireframe-Classes)

**Source:**

* 📁  `WireframeDev/classes/Walker.php`
* :octocat: [Master branch](https://github.com/mixatheme/Wireframe/blog/master/WireframeDev/classes/Walker.php)

[Top](https://github.com/mixatheme/Wireframe/wiki/Wireframe-Classes)


---