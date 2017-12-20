Here is some info on outputting source maps with scssphp. Source Maps are useful in debugging compiled css files using browser developer tools.

```
    $scss_fname = '/framework/scss/test.scss';  // input file
    $css_fname = '/framework/css/test.css';  // output file
    $vars = array(); // scss variables to pass

    include_once('scss.inc.php');
    $scss = new \Leafo\ScssPhp\Compiler();

    $scss->setSourceMap((int)SCSS_COMPILER_MAP);  // 0=no .map; 1=inline .map; 2=output .map file
    $scss->setSourceMapOptions(array(
        'sourceMapWriteTo'  => '/srv/www/tmp/css/' . str_replace("/", "_", $scss_fname) . ".map",
        'sourceMapURL'      => '/tmp/css/' . str_replace("/", "_", $scss_fname) . ".map",
        'sourceMapFilename' => $css_fname,  // url location of .css file
        'sourceMapBasepath' => '/srv/www',  // difference between file & url locations, removed from ALL source files in .map
        'sourceRoot'        => '/',
    ));

    $scss->setVariables($vars);
    $css = $scss->compile(file_get_contents($scss_fname), $scss_fname);  // this call takes care of saving/embedding the map file
    file_put_contents($css, $css_fname);  // save the compiled css file
```