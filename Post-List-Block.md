Post list block `kunoichi/posts` is a list of posts in various conditions.
You can register your own styles.

## Register Styles

To register styles, filter `kbl_post_list_templates`.

```php
add_filter( 'kbl_post_list_templates', function( $templates ) {
	return [
		'cards'         => __( 'Card List', 'domain' ),
		'tile'          => __( 'Tile List', 'domain' ),
		'thumbnails'    => __( 'Thumbnail List', 'domain' ),
	];
} );
```
Now each block can select style.

## Template Structure

Post list block is a [dynamic block](https://developer.wordpress.org/block-editor/tutorials/block-tutorial/creating-dynamic-blocks/).

It retrieves the posts with your criteria and makes `WP_Query` loop.
Inside each loop, a template in a specific path(`template-parts/kbl/post-loop-{$style}`) will be load.

```
your-theme-dir
  - template-parts
    - kbl
      - loop-post-cards.php
      - loop-post-tile.php
      - loop-post-thumbnails.php
```

This file is loaded via `get_template_part`, so you can use loop functions(e.g. `the_title()`)

## Wrapper

The default wrapper of a post list block is `<div class="CLASS_NAME"></div>`.
`CLASS_NAME` consists of:

- kbl-post-list
- Block editor's advanced class.

You can customize wrapper with filter hooks below:

- `kbl_post_list_class_name` to change the class name(an array of class name). 
- `kbl_post_list_pre` to change the start tag of the wrapper.
- `kbl_post_list_after` to change the end tag of the wrapper.