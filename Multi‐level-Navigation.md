The plugin [i18n](https://github.com/GetSimpleCMS-CE-plugins/plugin-i18n/archive/refs/heads/main.zip) additionally provides a hierarchical multi-language aware navigation menu and breadcrumbs. But you don't need to have a multi-language website to use this simple navigation.

The plugin enhances the user interface for defining a page's position in a multi-level menu tree, e.g.
![i18n-parent](https://github.com/user-attachments/assets/80b9dcdd-07ee-41e5-a2cc-bbaf0f2c9e21)

## Installation

Download the plugin from [https://github.com/GetSimpleCMS-CE-plugins](https://github.com/GetSimpleCMS-CE-plugins/plugin-i18n/archive/refs/heads/main.zip), unzip it and copy it to the plugins directory of your GetSimple installation.

## Usage

Set the page's parent and order in the menu on the page edit view or use the Pages/Edit Navigation Structure view in your GetSimple administration.

Insert the following fragment into your template(s):

`<?php get_i18n_navigation(return_page_slug(), minlevel, maxlevel, show); ?>`

where minlevel and maxlevel define which levels of the navigation should be displayed. Level 0 is the top-most level, i.e. all pages with no parent page. show can be one of the following constants:

* I18N_SHOW_NORMAL: the minlevel level of the menu is shown and all higher levels if they are necessary to show the current page as well as all children of the current page
* I18N_SHOW_MENU: all levels of the menu from minlevel to maxlevel are shown independent of the current page (for use with dropdown menus)
* I18N_SHOW_PAGES: like I18N_SHOW_MENU, but all pages not in the menu are shown, too (for use as site map)
* I18N_SHOW_TITLES: like I18N_SHOW_PAGES, but the page titles are shown, even if menu texts are specified (for use as site map)
* I18N_SHOW_LANGUAGE: like I18N_SHOW_NORMAL, but only menu items are shown that exist in the current language.

For a simple menu bar (top-most level only), use:

`<?php get_i18n_navigation(return_page_slug()); ?>`

To display the remaining levels in the side bar, use:

`<?php get_i18n_navigation(return_page_slug(),1,99); ?>`

To display only those menu entries that are available in the current language, use:

`<?php get_i18n_navigation(return_page_slug(),1,99,I18N_SHOW_LANGUAGE); ?>`

Do display breadcrumbs, put something like the following into your template:

`<div class="breadcrumbs">`
  `<a href="<?php echo find_url('index',null); ?>">home</a>`
  `<?php get_i18n_breadcrumbs(return_page_slug()); ?>`
`</div>`

To display a site map with all pages:

`<?php get_i18n_navigation('index',0,99,I18N_SHOW_PAGES); ?>`

If you want to only display the pages that are shown in the menu, use I18N_SHOW_MENU as 4th parameter. You can put this code in a component and include it in your page with the [DynPages plugin](http://web.archive.org/web/20230925210349/http://mvlcek.bplaced.net/get-simple/dynpages/).

## Please see also the following examples:

### Breadcrumbs

Breadcrumbs are supported by the I18N plugin.

To display breadcrumbs put something like the following into your template:

```php
<div class="breadcrumbs">
  <a href="<?php echo find_url('index',null); ?>">home</a>
  <?php get_i18n_breadcrumbs(return_page_slug()); ?>
</div>
```

### Left-side Navigation

This is the standard navigation on this site.

The HTML-Code of this page looks like this:
```php
<html>
...
<body>
  <div id="head">
    ...
  </div>
  <div id="main">
    <div id="navigation">
      <ul><?php get_i18n_navigation(return_page_slug(), 0, 100); ?></ul>
    </div>
    <div id="content">
      <h1 id="pagetitle"><?php get_page_title(); ?></h1>
      <?php get_page_content(); ?>
    </div>
    <div id="footer">
      ...
    </div>
  </div>
</body>
</html>
```

### Top Menu & Left-side Navigation

Here we have a menu bar at the top (please ignore its look and concentrate on its behaviour) and all the children of the selected menu item on the left side.

The HTML-Code of this page looks like this:
```php
<html>
...
<body>
  <div id="head">
    ...
    <div class="sitemenu">
      <ul><?php get_i18n_navigation(return_page_slug(), 0, 0); ?></ul>
    </div>
    <div style="clear:both"></div>
  </div>
  <div id="main">
    <div id="navigation">
      <ul><?php get_i18n_navigation(return_page_slug(), 1, 100); ?></ul>
    </div>
    <div id="content">
      <h1 id="pagetitle"><?php get_page_title(); ?></h1>
      <?php get_page_content(); ?>
    </div>
    <div id="footer">
      ...
    </div>
  </div>
</body>
</html>
```

The (functionally) relevant entries in the CSS are:
```css
.sitemenu { position:relative; }
.sitemenu li { float:left; }
.sitemenu li.current > a { font-weight:800; } 
.sitemenu li.currentpath > a { font-weight:800; }
```

### Pulldown Menu & Left-side Navigation

Here we have a menu bar at the top with pulldown menus (please ignore its look and concentrate on its behaviour) and all the children of the selected top level menu item on the left side. That means that level 1 is displayed in the pulldown menus and on the left side.

The pulldown menus are implemented purely with CSS and might not work in non-standard-conform browsers (IE!).

The HTML-Code of this page looks like this:
```php
<html>
...
<body>
  <div id="head">
    ...
    <div class="sitemenu">
      <ul><?php get_i18n_navigation(return_page_slug(),0,1,I18N_SHOW_MENU); ?></ul>
    </div>
    <div style="clear:both"></div>
  </div>
  <div id="main">
    <div id="navigation">
      <ul><?php get_i18n_navigation(return_page_slug(),1,100); ?></ul>
    </div>
    <div id="content">
      <h1 id="pagetitle"><?php get_page_title(); ?></h1>
      <?php get_page_content(); ?>
    </div>
    <div id="footer">
      ...
    </div>
  </div>
</body>
</html>
```

The (functionally) relevant entries in the CSS are:
```css
.sitemenu { position:relative; height: 1.4em; }
.sitemenu ul { position:absolute; list-style: none; }
.sitemenu li { float:left; }
.sitemenu li ul { display:none; }
.sitemenu li:hover ul { display:block; }
.sitemenu li.current > a { font-weight:800; } 
.sitemenu li.currentpath > a { font-weight:800; }
```

### Display child pages

If you want to always display all the child pages of page main1, this is easily done with
```php
<ul><?php get_i18n_navigation('main1',1,9); ?></ul>
```

But if you also want to mark the menu item, if one of these child pages is selected, and display the child page's children in the menu, it is slightly complexer:
```php
<ul>
<?php
  $bc = return_i18n_breadcrumbs(return_page_slug());
  get_i18n_navigation($bc[0]['url']=='main1'?return_page_slug():'main1',1,9);
?>
</ul>
```

To display all child pages of the current top menu as title, but do so only if there are child pages, use the following code:
```php
<?php
  $bc = return_i18n_breadcrumbs(return_page_slug());
  $slug = $bc[0]['url'];
  $pages = return_i18n_pages();
  if (@$pages[$slug]['children']) {
    echo '<h3>'.$bc[0]['menu'].'</h3>';
    echo '<ul class="sidemenu">';
    get_i18n_navigation(return_page_slug(),1,99);
    echo '</ul>';
  }
?>
```

If you want to show only one level, use 1 as 3rd parameter to get_i18n_navigation.

You could show the title instead of the menu text by using $bc[0]['title'].


### Page Navigation

If you need to show links on a page to the previous and next sibling pages, you can use the following code in a component named e.g. pagenav:
```php
<?php
  $slug = (string) return_page_slug();
  $bc = return_i18n_breadcrumbs($slug);
  $level = count($bc) - 1;
  $nav = return_i18n_menu_data($slug,$level,$level,I18N_SHOW_PAGES);
  $i = 0;
  while ($i < count($nav) && $nav[$i]['url'] != $slug) $i++;
  if ($i > 0) {
    echo '<a href="'.find_i18n_url($nav[$i-1]['url'],$nav[$i-1]['parent']).
         '">&lt;&lt; '.$nav[$i-1]['title'].'</a>&nbsp;&nbsp;&nbsp;';
  }
  if ($i+1 < count($nav)) {
    echo '<a href="'.find_i18n_url($nav[$i+1]['url'],$nav[$i+1]['parent']).
         '">'.$nav[$i+1]['title'].' &gt;&gt;</a>';
  }
?>
```

Because of I18N_SHOW_PAGES it does not matter, if the pages are in the menu or not. You could also show the menu text with $nav[...]['menu'] or show previous and next links in separate components.

You can then include this component in your page using the [DynPages plugin](http://web.archive.org/web/20221207200517/http://mvlcek.bplaced.net/get-simple/dynpages/) with

```php
{% pagenav %}
```

or in your template using
```php
<?php get_i18n_component('pagenav'); ?>
```


### Multiple independent menus

If you need multiple independent menus, you can create (empty) dummy root pages and arrange all menu items below either of them, e.g.
```
menu1
   item1-1
   item1-2
   ...
menu2
   item2-1
   item2-2
   ...
```

Then to display a menu, use the following code (here for menu1):
```php
<ul>
<?php
  $bc = return_i18n_breadcrumbs(return_page_slug());
  get_i18n_navigation($bc[0]['url']=='menu1'?return_page_slug():'menu1',1,99);
?>
</ul>
```

Unless you use reasonable names for the dummy pages, you should probably not use the %parent% page in the custom permalink structure.

(If all but one of the menus are rather static, you could also hardcode them into your template instead)


### Navigation Demo

This is a demo showing various navigational case studies.
Referencing other pages

In our example we have destinations, like 'Honduras', and we have other pages, like fish tales, that describe something taking place at these destinations.

If a destination is shown, we want to show everything taking place at this destination, and when a page is shown, which takes places at any destination(s), we want to show these destinations.

To describe where a page's content takes place, we just tag the page (in Tags/Keywords) with a tag '_dest_' + destination slug, e.g. with '_dest_honduras' (without quotes), if it takes place in Honduras (the page having slug honduras).

We organize the pages in a hierarchical structure:

* Destinations (slug destinations)
     * Honduras (slug honduras)
     * Maledives (slug maledives)
     * ...
* Liveaboards (slug liveaboards)
     * Aggressor Fleet (tagged with _dest_maledives, _dest_honduras, ...)
     * Explorer Ventures (tagged with _dest_maledives, ...)
     * ...
* Dive Expeditions (slug expeditions)
     * ...
* Fish Tales (slug tales)
     * ...

We also need to install the [I18N Plugin](http://web.archive.org/web/20221207200517/http://get-simple.info/extend/plugin/i18n/69/).
Showing a filtered menu

To show a side bar menu with all Liveaboards, Dive Expeditions and Fish Tales, we create a component filtered-by-destination:
```php
<?php
  global $args;
  // the parent page for the items to display, e.g. 'expeditions'
  $parent = $args[0];
  // the current page, which should be a destination
  $slug = (string) return_page_slug();
  // the cached page information
  $pages = return_i18n_pages(); 
  $filtered = array();
  // the array with all items below the parent
  $entries = return_i18n_menu_data($parent, 1, 1, I18N_SHOW_NORMAL);
  foreach ($entries as $entry) {
    $url = $entry['url'];
    // split the tags/keywords (string) into an array
    $tags = preg_split('/\s*,\s*/',$pages[$url]['tags']);
    // only items in the current destination are used
    if (in_array('_dest_'.$slug, $tags)) $filtered[] = $entry;
  }
  // display all filtered items, if there are any
  if (count($filtered) > 0) {
    echo '<h3>'.$pages[$parent]['title'].'</h3>';
    echo '<ul class="menu">';
    foreach ($filtered as $entry) {
      echo '<li><a href="'.find_i18n_url($entry['url'],$parent).'">'.$entry['title'].'</a></li>';
    }
    echo '</ul>';
  }
?>
```

and call it in the template with
```php
  get_i18n_component('filtered-by-destination','liveaboards');
  get_i18n_component('filtered-by-destination','expeditions');
  get_i18n_component('filtered-by-destination','tales');
```

**Showing all referenced pages**

To show all pages that the current page references via the tags like _dest_honduras, we create another component destinations:
```php
<?php
  $slug = (string) return_page_slug();
  // the cached page information
  $pages = return_i18n_pages();
  echo '<h3>Destinations</h3>';
  echo '<ul class="menu">';
  // split the tags/keywords (string) into an array
  $tags = preg_split('/\s*,\s*/',$pages[$slug]['tags']);
  foreach ($tags as $tag) {
    // show the pages denoted by destination tags
    if (substr($tag,0,6) == '_dest_') {
      $url = substr($tag,6);
      echo '<li><a href="'.find_i18n_url($url,$pages[$url]['parent']).'">'.$pages[$url]['title'].'</a></li>';
    }
  }
  echo '</ul>';
?>
```

and call it in the template with

```php
get_i18n_component('destinations');
```

**Putting all together**

To create the effect as shown in this demo, we put the following code into the template:
```php
<?php
$slug = (string) return_page_slug();
$parent = (string) get_parent(false);
$pages = return_i18n_pages();
if ($slug == 'destinations' || $slug == 'liveaboards' || $slug == 'expeditions') {
  echo '<h3>'.get_page_title(false).'</h3>';
  echo '<ul class="menu">';
  get_i18n_navigation($slug, 1, 1, I18N_SHOW_NORMAL);
  echo '</ul>';
} else if ($parent == 'destinations') {
  echo '<h3>Destination</h3>';
  echo '<ul class="menu"><li class="current"><a href="'.get_i18n_page_url(true).'">'.get_page_title(false).'</a></li></ul>';
  get_i18n_component('filtered-by-destination','liveaboards');
  get_i18n_component('filtered-by-destination','expeditions');
  get_i18n_component('filtered-by-destination','tales');
} else if ($parent == 'liveaboards' || $parent == 'expeditions' || $parent == 'tales') {
  get_i18n_component('destinations');
  echo '<h3>'.$pages[$parent]['title'].'</h3>';
  echo '<ul class="menu">';
  get_i18n_navigation($slug, 1, 1, I18N_SHOW_NORMAL);
  echo '</ul>';
}
?>
```

### I18N Navigation - Custom Rendering

From version 3.0 onwards you can specify a component name as last parameter to get_i18n_navigation($slug, $minlevel=0, $maxlevel=0, $show=I18N_SHOW_NORMAL, $component=null).

To imitate the standard menu you could use a component like this:
```php
<li class="<?php echo $item->classes; ?>">
  <a href="<?php echo htmlspecialchars($item->link); ?>">
    <?php echo htmlspecialchars($item->text); ?>
  </a>
  <?php if ($item->isOpen) { ?>
    <ul><?php $item->outputChildren(); ?></ul>
  <?php } ?>
</li>
```

The following attributes to the current navigation item $item are available:

* slug - the slug of the page of this item
* parent - the parent of the page
* classes - the CSS classes that would be used for the <li> with standard rendering
* text - the menu text
* title - the title of the page
* isCurrent - true, if this is the currently active item, i.e. the current page or one of the children of this page that are not in the menu
* isCurrentPath - true, if this is the parent or an "ancestor" of the currently active item
* hasChildren - true, if this item has child items
* isOpen - true, if this item has child items (pages), which are currently shown in the menu
* isClosed - true, if this item has child items (pages), which are currently not visible in the menu
* showTitles - true, if the flag I18N_SHOW_TITLE was used in the call
* link - the link to the page
* simpleLink - the link to the page (does not contain a ?lang=.. parameter)

The following attributes are lazily loaded from the page files - thus they might slow down the menu rendering, if used for large menus:

* content - the content of the page
* tags - the tags/keywords of the page as array of strings
* any custom fields, e.g. specify image to get the custom/special field named image.

Additionally there is the function

* outputChildren() - output the children of the item. Call it only if $item->isOpen is true.



## Internal/external Links

To add internal or external links in your navigation menu, do the following:

* Install the [I18N Custom Fields plugin](https://github.com/GetSimpleCMS-CE-plugins/plugin-i18n-CustomFields).
* Goto Plugins/Configure Custom Fields in your GetSimple administration and create a field of type link with name link.
* For each link create an empty page with a title and Add-to-menu = yes and enter an external link into the field link (or select an internal page using the browse functionality).
* Make sure these empty pages have the correct parent and position in the navigation structure.

## API

### Public functions:

* return_i18n_pages()
* returns an associative array of pages with the attributes url (slug), menuData, menuOrder, title, menu, parent (the parent's url/slug) and the other languages' titles and menus (as e.g. title_en, menu_en). Additionally a sorted array of the children urls/slugs is available in the attribute children. The page with url/slug null contains the toplevel pages in the children array.
* return_i18n_structure($slug=null, $menuOnly=true, $slugToIgnore=null)
* returns the structure of the site in a flat sorted array where each entry is an associative array with the attributes url (slug), menuStatus, title, menu and level. If $slug is given, only the children (and their children, ...) of this page are returned. $menuOnly = false returns all pages, even if they are not in the menu. If $slugToIgnore is given, this page and all its children (...) are ignored.
* return_i18n_menu_data($slug, $minlevel=0, $maxlevel=0, $show=I18N_SHOW_NORMAL)
* returns the menu tree from level $minlevel to $maxlevel, where the children of the $slug and of all (recursive) parents of the $slug are shown, if permitted by level and the menuStatus attribute of the child. A parent with menuStatus = N is not shown and neither are its children. With $show =
    * I18N_SHOW_MENU all sub menus are shown independent of the current page,
    * I18N_SHOW_PAGES and I18N_SHOW_TITLES show all pages whether they are in the menu or not (the latter shows titles instead of menu texts) and
    * I18N_SHOW_LANGUAGE is like I18N_SHOW_NORMAL, but only shows pages in the current language. A tree node has the attributes parent, url (slug, String), title, menu (localized strings), children (array), current (true, if current page) and currentpath (true, if in path to current page).
* (3.0+) The parameter $show can be defined as a combination of the following constants (e.g. instead of I18N_SHOW_NORMAL you can use I18N_FILTER_MENU | I18N_FILTER_CURRENT | I18N_OUTPUT_MENU) (do NOT use these constants together with the I18N_SHOW_* constants)
    * I18N_FILTER_NONE - no filter (private pages are always filtered)
    * I18N_FILTER_CURRENT - show children of given page and all siblings and parents/siblings
    * I18N_FILTER_LANGUAGE - show only pages in current language
    * I18N_FILTER_MENU - show only menu pages
    * I18N_OUTPUT_MENU - output menu title
    * I18N_OUTPUT_TITLE - output page title
* return_i18n_breadcrumbs($slug)
* returns an array with breadcrumbs, each with attributes url, parent, menu, title.

### Display functions:

* get_i18n_navigation($slug, $minlevel=0, $maxlevel=0, $show=I18N_SHOW_NORMAL)
outputs the (localized) menu for the $slug (the menu tree returned by return_i18n_menu_data, same parameters).

* (3.0+) get_i18n_navigation($slug, $minlevel=0, $maxlevel=0, $show=I18N_SHOW_NORMAL, $component=null)- you can specify a $component by name to do the rendering.

* get_i18n_breadcrumbs($slug)
    outputs the breadcrumbs each as " &raquo; <span class="breadcrumb"><a ...</a></span>"

* get_i18n_link($slug)
    outputs a link to the given $slug with the title in the current language as text.