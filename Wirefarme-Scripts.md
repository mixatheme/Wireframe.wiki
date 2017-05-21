## framework.js
```php
// @TODO
```

## theme.js

**Container**
```php
function Container( images, forms, tables, widgets, comments ) {
	this.images		= images;
	this.forms		= forms;
	this.tables		= tables;
	this.widgets	= widgets;
	this.comments	= comments;
}
```

**Init**
```php
var init_bs3 = new Container(
	new BS3_Images.init(),
	new BS3_Forms.init(),
	new BS3_Tables.init(),
	new BS3_Comments.init(),
	new BS3_Widgets.init()
);
```

## navigation.js
```php
// @TODO
```

## skip-link-focus-fix.js
```php
// @TODO
```

## customizer.js
```php
// @TODO
```