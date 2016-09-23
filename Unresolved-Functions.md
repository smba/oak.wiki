These 25 functions weren't called although they were defined:
## Nibbleblog

* `sitemap` (static method) not directly called
* `textarea` static class method, called multiple times
* `set_hash` not called directly
* `set_form` directy called twice
* `format` static class method, called multiple times
* `DB_CATEGORIES` Constructor, called once
* `database` **database intercation**, method, called multiple times
* `meta_tags`
* `get_last_time`
* `span`
* `post`
* `DB_USERS`
* `get_list_by_post`
* `cut_words`
* `slug_exists`
* `approve`
* `set_blacklist`
* `name`
* `ip`
* `get_spam_level`
* `getPrevious`
* `set_fields_db`
* `set_settings`
* `ajax_header`

## Drupal
```
search_reindex_confirm
hook_field_formatter_settings_form
theme_system_themes_page
assert
system_status
system_site_information_settings_validate
drupal_get_filetransfer_info
offsetSet
module_test_altered_test_hook
_openid_meta_httpequiv
theme_locale_date_format_form
image_field_info
fetchAllAssoc
form_test_load_include_menu
xmlrpc_errno
clickLink
theme_menu_tree
installable
drupal_load_stylesheet_content
menu_edit_item_validate
date_iso8601
_aggregator_page_list
menu_tree
block_admin_demo
locale_add_language
```