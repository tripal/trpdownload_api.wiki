You can provide a summary to your user of the current download. This is **done before the file is generated** and is meant to provide context and a reminder of what they are waiting for. To provide a summary, specify the 'summarize' key under 'functions' to define a custom function which will generate a very short summary.

````php
/**
 * Implements hook_register_trpdownload_type().
 */
function trpdownload_example_register_trpdownload_type() {
  $types = array();

  // The example download type will be used for the following example:
  $types['feature_csv'] = array(
    'type_name' => 'Feature CSV',
    'format' => 'Comma-separated Values',
    'functions' => array(
      'generate_file' => 'trpdownload_feature_csv_generate_file',
      // NOTE: provide a summary to the user on the download page.
      'summarize' => 'trpdownload_feature_csv_summarize_download',
      'get_filename' => 'trpdownload_feature_csv_get_filename',
      'get_file_suffix' => 'trpdownload_feature_csv_get_suffix',
    ),
  );

  return $types;
}
````

Your custom function will be passed all the query arguments from the path passed to the Tripal Download API. You can then use this information to generate a short snippet of HTML (I recommend an unordered list) to summarize the file that will be generated.

````php
/** 
 * Summarize the current download for Feature CSV download type.
 *
 * @param $vars
 *   An array of variables available to this function.
 * @return
 *   A string representing the summary (can include html).
 */
function trpdownload_feature_csv_summarize_download($vars) {

}
````

The following is available within vars:
* download_args
   * q: all the arguments in the path passed to the Tripal Download API
   * safe_site_name: a sanitized version of the site-name for use in filenames
   * type_info: what you defined in hook_register_trpdownload_type() for the current download type
