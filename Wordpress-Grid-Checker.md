## Adding Grid Checker to Wordpress

### Add the Template Part

First step is to add the template part to the theme. Create a directory under `template-parts` called `ts-custom`. Then create a file called `ts-grid.php`. Paste the following code, make sure to change the package name to the current theme name

```
<?php
/**
 * Template part for displaying our custom visual TS Grid layout guide.
 *
 * @link https://codex.wordpress.org/Template_Hierarchy
 *
 * @package ts_theme
 */

?>
<div id="grid-checker" class="grid">
	<p></p>
	<p></p>
	<p></p>
	<p></p>
	<p></p>
	<p></p>
	<p></p>
	<p></p>
	<p></p>
	<p></p>
	<p></p>
	<p></p>
</div>
```


### Display the Template Part

Step two is to pull in the template part created above into the theme. Paste the following code inside of `header.php` under the body tag. 

```
<!-- 12-Grid Layout Checker -->
<?php
if ( get_query_var( 'show-grid' ) ) {
	get_template_part( 'template-parts/ts-custom/ts-grid' );
}
?>
<!-- END 12-Grid Layout Checker -->
```

### Adding the URL Query

The last step is to add a function that will enable the URL query `?show-grid=1` that will make the theming grid guides visible above your site's content. Inside of `functions.php` paste the following code

```
/**
 * Adds a URL query (?show-grid) that makes the theming grid guide visible.
 *
 * @param array $public_query_vars The array of whitelisted query variable names.
 *
 * @return array.
 */
function add_grid_query( $public_query_vars ) {
	$public_query_vars[] = 'show-grid';

	return $public_query_vars;
}

add_filter( 'query_vars', 'add_grid_query' );
```

### Enable the Visual Grid Helper

The TS Custom ts-grid-checker has been created in order to provide Grid guidelines while theming. To turn it on, simply add `?show-grid=1` to the end of your project's url.