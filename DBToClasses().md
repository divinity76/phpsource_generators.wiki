DBToClasses takes an existing PDO connection, and a database name, and makes classes for all tables in it, each containing all their respective columns.


as an example, running this on a PhpBB3 database,
```php
<?php
declare(strict_types = 1);
require_once ('generators.inc.php');

$db = new PDO ( 'mysql:host=127.0.0.1;dbname=forumet;charset=utf8mb4', 'db_username', 'db_password', array (
		PDO::ATTR_EMULATE_PREPARES => false,
		PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION 
) );
echo classesToSourceCode ( DBToClasses ( $db, 'forumet' ) );
```

returns something like:

```php
class Phpbb3_acl_groups {
    /** @var integer $group_id */
    public $group_id;
    /** @var integer $forum_id */
    public $forum_id;
    /** @var integer $auth_option_id */
    public $auth_option_id;
    /** @var integer $auth_role_id */
    public $auth_role_id;
    /** @var integer $auth_setting */
    public $auth_setting;
}
class Phpbb3_acl_options {
    /** @var integer $auth_option_id */
    public $auth_option_id;
    /** @var string $auth_option */
    public $auth_option;
    /** @var integer $is_global */
    public $is_global;
    /** @var integer $is_local */
    public $is_local;
    /** @var integer $founder_only */
    public $founder_only;
}
class Phpbb3_acl_roles {
    /** @var integer $role_id */
    public $role_id;
    /** @var string $role_name */
    public $role_name;
    /** @var string $role_description */
    public $role_description;
    /** @var string $role_type */
    public $role_type;
    /** @var integer $role_order */
    public $role_order;
}
class Phpbb3_acl_roles_data {
    /** @var integer $role_id */
    public $role_id;
    /** @var integer $auth_option_id */
    public $auth_option_id;
    /** @var integer $auth_setting */
    public $auth_setting;
}
class Phpbb3_acl_users {
    /** @var integer $user_id */
    public $user_id;
    /** @var integer $forum_id */
    public $forum_id;
    /** @var integer $auth_option_id */
    public $auth_option_id;
    /** @var integer $auth_role_id */
    public $auth_role_id;
    /** @var integer $auth_setting */
    public $auth_setting;
}
class Phpbb3_ads {
    /** @var integer $ad_id */
    public $ad_id;
    /** @var string $ad_name */
    public $ad_name;
    /** @var string $ad_code */
    public $ad_code;
    /** @var integer $ad_views */
    public $ad_views;
    /** @var integer $ad_priority */
    public $ad_priority;
    /** @var integer $ad_enabled */
    public $ad_enabled;
    /** @var integer $all_forums */
    public $all_forums;
    /** @var integer $ad_clicks */
    public $ad_clicks;
    /** @var string $ad_note */
    public $ad_note;
    /** @var integer $ad_time */
    public $ad_time;
    /** @var integer $ad_time_end */
    public $ad_time_end;
    /** @var integer $ad_view_limit */
    public $ad_view_limit;
    /** @var integer $ad_click_limit */
    public $ad_click_limit;
    /** @var integer $ad_owner */
    public $ad_owner;
}
class Phpbb3_ads_forums {
    /** @var integer $ad_id */
    public $ad_id;
    /** @var integer $forum_id */
    public $forum_id;
}
class Phpbb3_ads_groups {
    /** @var integer $ad_id */
    public $ad_id;
    /** @var integer $group_id */
    public $group_id;
}
class Phpbb3_ads_in_positions {
    /** @var integer $ad_id */
    public $ad_id;
    /** @var integer $position_id */
    public $position_id;
    /** @var integer $ad_priority */
    public $ad_priority;
    /** @var integer $ad_enabled */
    public $ad_enabled;
    /** @var integer $all_forums */
    public $all_forums;
}
class Phpbb3_ads_positions {
    /** @var integer $position_id */
    public $position_id;
    /** @var string $lang_key */
    public $lang_key;
}
class Phpbb3_attachments {
    /** @var integer $attach_id */
    public $attach_id;
    /** @var integer $post_msg_id */
    public $post_msg_id;
    /** @var integer $topic_id */
    public $topic_id;
    /** @var integer $in_message */
    public $in_message;
    /** @var integer $poster_id */
    public $poster_id;
    /** @var integer $is_orphan */
    public $is_orphan;
    /** @var string $physical_filename */
    public $physical_filename;
    /** @var string $real_filename */
    public $real_filename;
    /** @var integer $download_count */
    public $download_count;
    /** @var string $attach_comment */
    public $attach_comment;
    /** @var string $extension */
    public $extension;
    /** @var string $mimetype */
    public $mimetype;
    /** @var integer $filesize */
    public $filesize;
    /** @var integer $filetime */
    public $filetime;
    /** @var integer $thumbnail */
    public $thumbnail;
}
class Phpbb3_banlist {
    /** @var integer $ban_id */
    public $ban_id;
    /** @var integer $ban_userid */
    public $ban_userid;
    /** @var string $ban_ip */
    public $ban_ip;
    /** @var string $ban_email */
    public $ban_email;
    /** @var integer $ban_start */
    public $ban_start;
    /** @var integer $ban_end */
    public $ban_end;
    /** @var integer $ban_exclude */
    public $ban_exclude;
    /** @var string $ban_reason */
    public $ban_reason;
    /** @var string $ban_give_reason */
    public $ban_give_reason;
}
class Phpbb3_bbcodes {
    /** @var integer $bbcode_id */
    public $bbcode_id;
    /** @var string $bbcode_tag */
    public $bbcode_tag;
    /** @var string $bbcode_helpline */
    public $bbcode_helpline;
    /** @var integer $display_on_posting */
    public $display_on_posting;
    /** @var string $bbcode_match */
    public $bbcode_match;
    /** @var string $bbcode_tpl */
    public $bbcode_tpl;
    /** @var string $first_pass_match */
    public $first_pass_match;
    /** @var string $first_pass_replace */
    public $first_pass_replace;
    /** @var string $second_pass_match */
    public $second_pass_match;
    /** @var string $second_pass_replace */
    public $second_pass_replace;
}
class Phpbb3_bookmarks {
    /** @var integer $topic_id */
    public $topic_id;
    /** @var integer $user_id */
    public $user_id;
}
class Phpbb3_bots {
    /** @var integer $bot_id */
    public $bot_id;
    /** @var integer $bot_active */
    public $bot_active;
    /** @var string $bot_name */
    public $bot_name;
    /** @var integer $user_id */
    public $user_id;
    /** @var string $bot_agent */
    public $bot_agent;
    /** @var string $bot_ip */
    public $bot_ip;
}
class Phpbb3_captcha_answers {
    /** @var integer $question_id */
    public $question_id;
    /** @var string $answer_text */
    public $answer_text;
}
class Phpbb3_captcha_questions {
    /** @var integer $question_id */
    public $question_id;
    /** @var integer $strict */
    public $strict;
    /** @var integer $lang_id */
    public $lang_id;
    /** @var string $lang_iso */
    public $lang_iso;
    /** @var string $question_text */
    public $question_text;
}
class Phpbb3_chat {
    /** @var integer $message_id */
    public $message_id;
    /** @var integer $chat_id */
    public $chat_id;
    /** @var integer $user_id */
    public $user_id;
    /** @var string $username */
    public $username;
    /** @var string $user_colour */
    public $user_colour;
    /** @var string $message */
    public $message;
    /** @var string $bbcode_bitfield */
    public $bbcode_bitfield;
    /** @var string $bbcode_uid */
    public $bbcode_uid;
    /** @var integer $bbcode_options */
    public $bbcode_options;
    /** @var integer $time */
    public $time;
}
class Phpbb3_chat_sessions {
    /** @var integer $user_id */
    public $user_id;
    /** @var string $username */
    public $username;
    /** @var string $user_colour */
    public $user_colour;
    /** @var integer $user_login */
    public $user_login;
    /** @var integer $user_firstpost */
    public $user_firstpost;
    /** @var integer $user_lastpost */
    public $user_lastpost;
    /** @var integer $user_lastupdate */
    public $user_lastupdate;
}
class Phpbb3_config {
    /** @var string $config_name */
    public $config_name;
    /** @var string $config_value */
    public $config_value;
    /** @var integer $is_dynamic */
    public $is_dynamic;
}
class Phpbb3_confirm {
    /** @var string $confirm_id */
    public $confirm_id;
    /** @var string $session_id */
    public $session_id;
    /** @var integer $confirm_type */
    public $confirm_type;
    /** @var string $code */
    public $code;
    /** @var integer $seed */
    public $seed;
    /** @var integer $attempts */
    public $attempts;
}
class Phpbb3_disallow {
    /** @var integer $disallow_id */
    public $disallow_id;
    /** @var string $disallow_username */
    public $disallow_username;
}
class Phpbb3_donation_data {
    /** @var integer $transaction_id */
    public $transaction_id;
    /** @var string $txn_id */
    public $txn_id;
    /** @var string $txn_type */
    public $txn_type;
    /** @var integer $confirmed */
    public $confirmed;
    /** @var integer $user_id */
    public $user_id;
    /** @var string $item_name */
    public $item_name;
    /** @var string $item_number */
    public $item_number;
    /** @var integer $payment_time */
    public $payment_time;
    /** @var string $business */
    public $business;
    /** @var string $payment_status */
    public $payment_status;
    /** @var float $payment_gross */
    public $payment_gross;
    /** @var float $payment_fee */
    public $payment_fee;
    /** @var string $payment_type */
    public $payment_type;
    /** @var string $mc_currency */
    public $mc_currency;
    /** @var string $payment_date */
    public $payment_date;
    /** @var string $payer_id */
    public $payer_id;
    /** @var string $payer_email */
    public $payer_email;
    /** @var string $payer_status */
    public $payer_status;
    /** @var string $first_name */
    public $first_name;
    /** @var string $last_name */
    public $last_name;
    /** @var string $memo */
    public $memo;
}
class Phpbb3_donation_perks {
    /** @var integer $perk_id */
    public $perk_id;
    /** @var string $perk_title */
    public $perk_title;
    /** @var string $perk_text */
    public $perk_text;
    /** @var string $perk_desc_bitfield */
    public $perk_desc_bitfield;
    /** @var integer $perk_desc_options */
    public $perk_desc_options;
    /** @var string $perk_desc_uid */
    public $perk_desc_uid;
    /** @var integer $perk_order */
    public $perk_order;
    /** @var integer $perk_active_date */
    public $perk_active_date;
    /** @var integer $perk_expire_date */
    public $perk_expire_date;
}
class Phpbb3_drafts {
    /** @var integer $draft_id */
    public $draft_id;
    /** @var integer $user_id */
    public $user_id;
    /** @var integer $topic_id */
    public $topic_id;
    /** @var integer $forum_id */
    public $forum_id;
    /** @var integer $save_time */
    public $save_time;
    /** @var string $draft_subject */
    public $draft_subject;
    /** @var string $draft_message */
    public $draft_message;
}
class Phpbb3_extension_groups {
    /** @var integer $group_id */
    public $group_id;
    /** @var string $group_name */
    public $group_name;
    /** @var integer $cat_id */
    public $cat_id;
    /** @var integer $allow_group */
    public $allow_group;
    /** @var integer $download_mode */
    public $download_mode;
    /** @var string $upload_icon */
    public $upload_icon;
    /** @var integer $max_filesize */
    public $max_filesize;
    /** @var string $allowed_forums */
    public $allowed_forums;
    /** @var integer $allow_in_pm */
    public $allow_in_pm;
}
class Phpbb3_extensions {
    /** @var integer $extension_id */
    public $extension_id;
    /** @var integer $group_id */
    public $group_id;
    /** @var string $extension */
    public $extension;
}
class Phpbb3_forums {
    /** @var integer $forum_id */
    public $forum_id;
    /** @var integer $parent_id */
    public $parent_id;
    /** @var integer $left_id */
    public $left_id;
    /** @var integer $right_id */
    public $right_id;
    /** @var string $forum_parents */
    public $forum_parents;
    /** @var string $forum_name */
    public $forum_name;
    /** @var string $forum_desc */
    public $forum_desc;
    /** @var string $forum_desc_bitfield */
    public $forum_desc_bitfield;
    /** @var integer $forum_desc_options */
    public $forum_desc_options;
    /** @var string $forum_desc_uid */
    public $forum_desc_uid;
    /** @var string $forum_link */
    public $forum_link;
    /** @var string $forum_password */
    public $forum_password;
    /** @var integer $forum_style */
    public $forum_style;
    /** @var string $forum_image */
    public $forum_image;
    /** @var string $forum_logo */
    public $forum_logo;
    /** @var string $forum_rules */
    public $forum_rules;
    /** @var string $forum_rules_link */
    public $forum_rules_link;
    /** @var string $forum_rules_bitfield */
    public $forum_rules_bitfield;
    /** @var integer $forum_rules_options */
    public $forum_rules_options;
    /** @var string $forum_rules_uid */
    public $forum_rules_uid;
    /** @var integer $forum_topics_per_page */
    public $forum_topics_per_page;
    /** @var integer $forum_type */
    public $forum_type;
    /** @var integer $forum_status */
    public $forum_status;
    /** @var integer $forum_posts */
    public $forum_posts;
    /** @var integer $forum_topics */
    public $forum_topics;
    /** @var integer $forum_topics_real */
    public $forum_topics_real;
    /** @var integer $forum_last_post_id */
    public $forum_last_post_id;
    /** @var integer $forum_last_poster_id */
    public $forum_last_poster_id;
    /** @var string $forum_last_post_subject */
    public $forum_last_post_subject;
    /** @var integer $forum_last_post_time */
    public $forum_last_post_time;
    /** @var string $forum_last_poster_name */
    public $forum_last_poster_name;
    /** @var string $forum_last_poster_colour */
    public $forum_last_poster_colour;
    /** @var integer $forum_flags */
    public $forum_flags;
    /** @var integer $display_subforum_list */
    public $display_subforum_list;
    /** @var integer $display_on_index */
    public $display_on_index;
    /** @var integer $enable_indexing */
    public $enable_indexing;
    /** @var integer $enable_icons */
    public $enable_icons;
    /** @var integer $enable_prune */
    public $enable_prune;
    /** @var integer $prune_next */
    public $prune_next;
    /** @var integer $prune_days */
    public $prune_days;
    /** @var integer $prune_viewed */
    public $prune_viewed;
    /** @var integer $prune_freq */
    public $prune_freq;
    /** @var integer $forum_options */
    public $forum_options;
}
class Phpbb3_forums_access {
    /** @var integer $forum_id */
    public $forum_id;
    /** @var integer $user_id */
    public $user_id;
    /** @var string $session_id */
    public $session_id;
}
class Phpbb3_forums_track {
    /** @var integer $user_id */
    public $user_id;
    /** @var integer $forum_id */
    public $forum_id;
    /** @var integer $mark_time */
    public $mark_time;
}
class Phpbb3_forums_watch {
    /** @var integer $forum_id */
    public $forum_id;
    /** @var integer $user_id */
    public $user_id;
    /** @var integer $notify_status */
    public $notify_status;
}
class Phpbb3_groups {
    /** @var integer $group_id */
    public $group_id;
    /** @var integer $group_type */
    public $group_type;
    /** @var integer $group_founder_manage */
    public $group_founder_manage;
    /** @var string $group_name */
    public $group_name;
    /** @var string $group_desc */
    public $group_desc;
    /** @var string $group_desc_bitfield */
    public $group_desc_bitfield;
    /** @var integer $group_desc_options */
    public $group_desc_options;
    /** @var string $group_desc_uid */
    public $group_desc_uid;
    /** @var integer $group_display */
    public $group_display;
    /** @var string $group_avatar */
    public $group_avatar;
    /** @var integer $group_avatar_type */
    public $group_avatar_type;
    /** @var integer $group_avatar_width */
    public $group_avatar_width;
    /** @var integer $group_avatar_height */
    public $group_avatar_height;
    /** @var integer $group_rank */
    public $group_rank;
    /** @var string $group_colour */
    public $group_colour;
    /** @var integer $group_sig_chars */
    public $group_sig_chars;
    /** @var integer $group_receive_pm */
    public $group_receive_pm;
    /** @var integer $group_message_limit */
    public $group_message_limit;
    /** @var integer $group_max_recipients */
    public $group_max_recipients;
    /** @var integer $group_legend */
    public $group_legend;
    /** @var integer $group_skip_auth */
    public $group_skip_auth;
}
class Phpbb3_icons {
    /** @var integer $icons_id */
    public $icons_id;
    /** @var string $icons_url */
    public $icons_url;
    /** @var integer $icons_width */
    public $icons_width;
    /** @var integer $icons_height */
    public $icons_height;
    /** @var integer $icons_order */
    public $icons_order;
    /** @var integer $display_on_posting */
    public $display_on_posting;
}
class Phpbb3_lang {
    /** @var integer $lang_id */
    public $lang_id;
    /** @var string $lang_iso */
    public $lang_iso;
    /** @var string $lang_dir */
    public $lang_dir;
    /** @var string $lang_english_name */
    public $lang_english_name;
    /** @var string $lang_local_name */
    public $lang_local_name;
    /** @var string $lang_author */
    public $lang_author;
}
class Phpbb3_log {
    /** @var integer $log_id */
    public $log_id;
    /** @var integer $log_type */
    public $log_type;
    /** @var integer $user_id */
    public $user_id;
    /** @var integer $forum_id */
    public $forum_id;
    /** @var integer $topic_id */
    public $topic_id;
    /** @var integer $reportee_id */
    public $reportee_id;
    /** @var string $log_ip */
    public $log_ip;
    /** @var integer $log_time */
    public $log_time;
    /** @var string $log_operation */
    public $log_operation;
    /** @var string $log_data */
    public $log_data;
    /** @var integer $album_id */
    public $album_id;
    /** @var integer $image_id */
    public $image_id;
}
class Phpbb3_login_attempts {
    /** @var string $attempt_ip */
    public $attempt_ip;
    /** @var string $attempt_browser */
    public $attempt_browser;
    /** @var string $attempt_forwarded_for */
    public $attempt_forwarded_for;
    /** @var integer $attempt_time */
    public $attempt_time;
    /** @var integer $user_id */
    public $user_id;
    /** @var string $username */
    public $username;
    /** @var string $username_clean */
    public $username_clean;
}
class Phpbb3_mchat {
    /** @var integer $message_id */
    public $message_id;
    /** @var integer $user_id */
    public $user_id;
    /** @var string $user_ip */
    public $user_ip;
    /** @var string $message */
    public $message;
    /** @var string $bbcode_bitfield */
    public $bbcode_bitfield;
    /** @var string $bbcode_uid */
    public $bbcode_uid;
    /** @var integer $bbcode_options */
    public $bbcode_options;
    /** @var integer $message_time */
    public $message_time;
    /** @var integer $forum_id */
    public $forum_id;
    /** @var integer $post_id */
    public $post_id;
}
class Phpbb3_mchat_config {
    /** @var string $config_name */
    public $config_name;
    /** @var string $config_value */
    public $config_value;
}
class Phpbb3_mchat_sessions {
    /** @var integer $user_id */
    public $user_id;
    /** @var integer $user_lastupdate */
    public $user_lastupdate;
    /** @var string $user_ip */
    public $user_ip;
}
class Phpbb3_moderator_cache {
    /** @var integer $forum_id */
    public $forum_id;
    /** @var integer $user_id */
    public $user_id;
    /** @var string $username */
    public $username;
    /** @var integer $group_id */
    public $group_id;
    /** @var string $group_name */
    public $group_name;
    /** @var integer $display_on_index */
    public $display_on_index;
}
class Phpbb3_mods {
    /** @var integer $mod_id */
    public $mod_id;
    /** @var integer $mod_active */
    public $mod_active;
    /** @var integer $mod_time */
    public $mod_time;
    /** @var string $mod_dependencies */
    public $mod_dependencies;
    /** @var string $mod_name */
    public $mod_name;
    /** @var string $mod_description */
    public $mod_description;
    /** @var string $mod_version */
    public $mod_version;
    /** @var string $mod_author_notes */
    public $mod_author_notes;
    /** @var string $mod_author_name */
    public $mod_author_name;
    /** @var string $mod_author_email */
    public $mod_author_email;
    /** @var string $mod_author_url */
    public $mod_author_url;
    /** @var string $mod_actions */
    public $mod_actions;
    /** @var string $mod_languages */
    public $mod_languages;
    /** @var string $mod_template */
    public $mod_template;
    /** @var string $mod_path */
    public $mod_path;
}
class Phpbb3_modules {
    /** @var integer $module_id */
    public $module_id;
    /** @var integer $module_enabled */
    public $module_enabled;
    /** @var integer $module_display */
    public $module_display;
    /** @var string $module_basename */
    public $module_basename;
    /** @var string $module_class */
    public $module_class;
    /** @var integer $parent_id */
    public $parent_id;
    /** @var integer $left_id */
    public $left_id;
    /** @var integer $right_id */
    public $right_id;
    /** @var string $module_langname */
    public $module_langname;
    /** @var string $module_mode */
    public $module_mode;
    /** @var string $module_auth */
    public $module_auth;
}
class Phpbb3_poll_options {
    /** @var integer $poll_option_id */
    public $poll_option_id;
    /** @var integer $topic_id */
    public $topic_id;
    /** @var string $poll_option_text */
    public $poll_option_text;
    /** @var integer $poll_option_total */
    public $poll_option_total;
}
class Phpbb3_poll_votes {
    /** @var integer $topic_id */
    public $topic_id;
    /** @var integer $poll_option_id */
    public $poll_option_id;
    /** @var integer $vote_user_id */
    public $vote_user_id;
    /** @var string $vote_user_ip */
    public $vote_user_ip;
}
class Phpbb3_posts {
    /** @var integer $post_id */
    public $post_id;
    /** @var integer $topic_id */
    public $topic_id;
    /** @var integer $forum_id */
    public $forum_id;
    /** @var integer $poster_id */
    public $poster_id;
    /** @var integer $icon_id */
    public $icon_id;
    /** @var string $poster_ip */
    public $poster_ip;
    /** @var integer $post_time */
    public $post_time;
    /** @var integer $post_approved */
    public $post_approved;
    /** @var integer $post_reported */
    public $post_reported;
    /** @var integer $enable_bbcode */
    public $enable_bbcode;
    /** @var integer $enable_smilies */
    public $enable_smilies;
    /** @var integer $enable_magic_url */
    public $enable_magic_url;
    /** @var integer $enable_sig */
    public $enable_sig;
    /** @var string $post_username */
    public $post_username;
    /** @var string $post_subject */
    public $post_subject;
    /** @var string $post_text */
    public $post_text;
    /** @var string $post_checksum */
    public $post_checksum;
    /** @var integer $post_attachment */
    public $post_attachment;
    /** @var string $bbcode_bitfield */
    public $bbcode_bitfield;
    /** @var string $bbcode_uid */
    public $bbcode_uid;
    /** @var integer $post_postcount */
    public $post_postcount;
    /** @var integer $post_edit_time */
    public $post_edit_time;
    /** @var string $post_edit_reason */
    public $post_edit_reason;
    /** @var integer $post_edit_user */
    public $post_edit_user;
    /** @var integer $post_edit_count */
    public $post_edit_count;
    /** @var integer $post_edit_locked */
    public $post_edit_locked;
}
class Phpbb3_privmsgs {
    /** @var integer $msg_id */
    public $msg_id;
    /** @var integer $root_level */
    public $root_level;
    /** @var integer $author_id */
    public $author_id;
    /** @var integer $icon_id */
    public $icon_id;
    /** @var string $author_ip */
    public $author_ip;
    /** @var integer $message_time */
    public $message_time;
    /** @var integer $enable_bbcode */
    public $enable_bbcode;
    /** @var integer $enable_smilies */
    public $enable_smilies;
    /** @var integer $enable_magic_url */
    public $enable_magic_url;
    /** @var integer $enable_sig */
    public $enable_sig;
    /** @var string $message_subject */
    public $message_subject;
    /** @var string $message_text */
    public $message_text;
    /** @var string $message_edit_reason */
    public $message_edit_reason;
    /** @var integer $message_edit_user */
    public $message_edit_user;
    /** @var integer $message_attachment */
    public $message_attachment;
    /** @var string $bbcode_bitfield */
    public $bbcode_bitfield;
    /** @var string $bbcode_uid */
    public $bbcode_uid;
    /** @var integer $message_edit_time */
    public $message_edit_time;
    /** @var integer $message_edit_count */
    public $message_edit_count;
    /** @var string $to_address */
    public $to_address;
    /** @var string $bcc_address */
    public $bcc_address;
    /** @var integer $message_reported */
    public $message_reported;
}
class Phpbb3_privmsgs_folder {
    /** @var integer $folder_id */
    public $folder_id;
    /** @var integer $user_id */
    public $user_id;
    /** @var string $folder_name */
    public $folder_name;
    /** @var integer $pm_count */
    public $pm_count;
}
class Phpbb3_privmsgs_rules {
    /** @var integer $rule_id */
    public $rule_id;
    /** @var integer $user_id */
    public $user_id;
    /** @var integer $rule_check */
    public $rule_check;
    /** @var integer $rule_connection */
    public $rule_connection;
    /** @var string $rule_string */
    public $rule_string;
    /** @var integer $rule_user_id */
    public $rule_user_id;
    /** @var integer $rule_group_id */
    public $rule_group_id;
    /** @var integer $rule_action */
    public $rule_action;
    /** @var integer $rule_folder_id */
    public $rule_folder_id;
}
class Phpbb3_privmsgs_to {
    /** @var integer $msg_id */
    public $msg_id;
    /** @var integer $user_id */
    public $user_id;
    /** @var integer $author_id */
    public $author_id;
    /** @var integer $pm_deleted */
    public $pm_deleted;
    /** @var integer $pm_new */
    public $pm_new;
    /** @var integer $pm_unread */
    public $pm_unread;
    /** @var integer $pm_replied */
    public $pm_replied;
    /** @var integer $pm_marked */
    public $pm_marked;
    /** @var integer $pm_forwarded */
    public $pm_forwarded;
    /** @var integer $folder_id */
    public $folder_id;
}
class Phpbb3_profile_fields {
    /** @var integer $field_id */
    public $field_id;
    /** @var string $field_name */
    public $field_name;
    /** @var integer $field_type */
    public $field_type;
    /** @var string $field_ident */
    public $field_ident;
    /** @var string $field_length */
    public $field_length;
    /** @var string $field_minlen */
    public $field_minlen;
    /** @var string $field_maxlen */
    public $field_maxlen;
    /** @var string $field_novalue */
    public $field_novalue;
    /** @var string $field_default_value */
    public $field_default_value;
    /** @var string $field_validation */
    public $field_validation;
    /** @var integer $field_required */
    public $field_required;
    /** @var integer $field_show_on_reg */
    public $field_show_on_reg;
    /** @var integer $field_show_profile */
    public $field_show_profile;
    /** @var integer $field_hide */
    public $field_hide;
    /** @var integer $field_no_view */
    public $field_no_view;
    /** @var integer $field_active */
    public $field_active;
    /** @var integer $field_order */
    public $field_order;
    /** @var integer $field_show_on_vt */
    public $field_show_on_vt;
}
class Phpbb3_profile_fields_data {
    /** @var integer $user_id */
    public $user_id;
    /** @var integer|null $pf_kommune */
    public $pf_kommune;
    /** @var string|null $pf_forer_av */
    public $pf_forer_av;
    /** @var string|null $pf_telefon */
    public $pf_telefon;
    /** @var string|null $pf_fulltnavn */
    public $pf_fulltnavn;
    /** @var string|null $pf_adresse */
    public $pf_adresse;
}
class Phpbb3_profile_fields_lang {
    /** @var integer $field_id */
    public $field_id;
    /** @var integer $lang_id */
    public $lang_id;
    /** @var integer $option_id */
    public $option_id;
    /** @var integer $field_type */
    public $field_type;
    /** @var string $lang_value */
    public $lang_value;
}
class Phpbb3_profile_lang {
    /** @var integer $field_id */
    public $field_id;
    /** @var integer $lang_id */
    public $lang_id;
    /** @var string $lang_name */
    public $lang_name;
    /** @var string $lang_explain */
    public $lang_explain;
    /** @var string $lang_default_value */
    public $lang_default_value;
}
class Phpbb3_qa_confirm {
    /** @var string $session_id */
    public $session_id;
    /** @var string $confirm_id */
    public $confirm_id;
    /** @var string $lang_iso */
    public $lang_iso;
    /** @var integer $question_id */
    public $question_id;
    /** @var integer $attempts */
    public $attempts;
    /** @var integer $confirm_type */
    public $confirm_type;
}
class Phpbb3_ranks {
    /** @var integer $rank_id */
    public $rank_id;
    /** @var string $rank_title */
    public $rank_title;
    /** @var integer $rank_min */
    public $rank_min;
    /** @var integer $rank_special */
    public $rank_special;
    /** @var string $rank_image */
    public $rank_image;
}
class Phpbb3_reports {
    /** @var integer $report_id */
    public $report_id;
    /** @var integer $reason_id */
    public $reason_id;
    /** @var integer $post_id */
    public $post_id;
    /** @var integer $user_id */
    public $user_id;
    /** @var integer $user_notify */
    public $user_notify;
    /** @var integer $report_closed */
    public $report_closed;
    /** @var integer $report_time */
    public $report_time;
    /** @var string $report_text */
    public $report_text;
    /** @var integer $pm_id */
    public $pm_id;
}
class Phpbb3_reports_reasons {
    /** @var integer $reason_id */
    public $reason_id;
    /** @var string $reason_title */
    public $reason_title;
    /** @var string $reason_description */
    public $reason_description;
    /** @var integer $reason_order */
    public $reason_order;
}
class Phpbb3_search_results {
    /** @var string $search_key */
    public $search_key;
    /** @var integer $search_time */
    public $search_time;
    /** @var string $search_keywords */
    public $search_keywords;
    /** @var string $search_authors */
    public $search_authors;
}
class Phpbb3_search_wordlist {
    /** @var integer $word_id */
    public $word_id;
    /** @var string $word_text */
    public $word_text;
    /** @var integer $word_common */
    public $word_common;
    /** @var integer $word_count */
    public $word_count;
}
class Phpbb3_search_wordmatch {
    /** @var integer $post_id */
    public $post_id;
    /** @var integer $word_id */
    public $word_id;
    /** @var integer $title_match */
    public $title_match;
}
class Phpbb3_sessions {
    /** @var string $session_id */
    public $session_id;
    /** @var integer $session_user_id */
    public $session_user_id;
    /** @var integer $session_forum_id */
    public $session_forum_id;
    /** @var integer $session_last_visit */
    public $session_last_visit;
    /** @var integer $session_start */
    public $session_start;
    /** @var integer $session_time */
    public $session_time;
    /** @var string $session_ip */
    public $session_ip;
    /** @var string $session_browser */
    public $session_browser;
    /** @var string $session_forwarded_for */
    public $session_forwarded_for;
    /** @var string $session_page */
    public $session_page;
    /** @var integer $session_viewonline */
    public $session_viewonline;
    /** @var integer $session_autologin */
    public $session_autologin;
    /** @var integer $session_admin */
    public $session_admin;
    /** @var integer $session_album_id */
    public $session_album_id;
}
class Phpbb3_sessions_keys {
    /** @var string $key_id */
    public $key_id;
    /** @var integer $user_id */
    public $user_id;
    /** @var string $last_ip */
    public $last_ip;
    /** @var integer $last_login */
    public $last_login;
}
class Phpbb3_sitelist {
    /** @var integer $site_id */
    public $site_id;
    /** @var string $site_ip */
    public $site_ip;
    /** @var string $site_hostname */
    public $site_hostname;
    /** @var integer $ip_exclude */
    public $ip_exclude;
}
class Phpbb3_smilies {
    /** @var integer $smiley_id */
    public $smiley_id;
    /** @var string $code */
    public $code;
    /** @var string $emotion */
    public $emotion;
    /** @var string $smiley_url */
    public $smiley_url;
    /** @var integer $smiley_width */
    public $smiley_width;
    /** @var integer $smiley_height */
    public $smiley_height;
    /** @var integer $smiley_order */
    public $smiley_order;
    /** @var integer $display_on_posting */
    public $display_on_posting;
}
class Phpbb3_styles {
    /** @var integer $style_id */
    public $style_id;
    /** @var string $style_name */
    public $style_name;
    /** @var string $style_copyright */
    public $style_copyright;
    /** @var integer $style_active */
    public $style_active;
    /** @var integer $template_id */
    public $template_id;
    /** @var integer $theme_id */
    public $theme_id;
    /** @var integer $imageset_id */
    public $imageset_id;
}
class Phpbb3_styles_imageset {
    /** @var integer $imageset_id */
    public $imageset_id;
    /** @var string $imageset_name */
    public $imageset_name;
    /** @var string $imageset_copyright */
    public $imageset_copyright;
    /** @var string $imageset_path */
    public $imageset_path;
}
class Phpbb3_styles_imageset_data {
    /** @var integer $image_id */
    public $image_id;
    /** @var string $image_name */
    public $image_name;
    /** @var string $image_filename */
    public $image_filename;
    /** @var string $image_lang */
    public $image_lang;
    /** @var integer $image_height */
    public $image_height;
    /** @var integer $image_width */
    public $image_width;
    /** @var integer $imageset_id */
    public $imageset_id;
}
class Phpbb3_styles_template {
    /** @var integer $template_id */
    public $template_id;
    /** @var string $template_name */
    public $template_name;
    /** @var string $template_copyright */
    public $template_copyright;
    /** @var string $template_path */
    public $template_path;
    /** @var string $bbcode_bitfield */
    public $bbcode_bitfield;
    /** @var integer $template_storedb */
    public $template_storedb;
    /** @var integer $template_inherits_id */
    public $template_inherits_id;
    /** @var string $template_inherit_path */
    public $template_inherit_path;
}
class Phpbb3_styles_template_data {
    /** @var integer $template_id */
    public $template_id;
    /** @var string $template_filename */
    public $template_filename;
    /** @var string $template_included */
    public $template_included;
    /** @var integer $template_mtime */
    public $template_mtime;
    /** @var string $template_data */
    public $template_data;
}
class Phpbb3_styles_theme {
    /** @var integer $theme_id */
    public $theme_id;
    /** @var string $theme_name */
    public $theme_name;
    /** @var string $theme_copyright */
    public $theme_copyright;
    /** @var string $theme_path */
    public $theme_path;
    /** @var integer $theme_storedb */
    public $theme_storedb;
    /** @var integer $theme_mtime */
    public $theme_mtime;
    /** @var string $theme_data */
    public $theme_data;
}
class Phpbb3_tapatalk_push_data {
    /** @var integer $push_id */
    public $push_id;
    /** @var string $author */
    public $author;
    /** @var integer $user_id */
    public $user_id;
    /** @var string $data_type */
    public $data_type;
    /** @var string $title */
    public $title;
    /** @var integer $data_id */
    public $data_id;
    /** @var integer $create_time */
    public $create_time;
}
class Phpbb3_tapatalk_users {
    /** @var integer $userid */
    public $userid;
    /** @var integer $announcement */
    public $announcement;
    /** @var integer $pm */
    public $pm;
    /** @var integer $subscribe */
    public $subscribe;
    /** @var integer $quote */
    public $quote;
    /** @var integer $newtopic */
    public $newtopic;
    /** @var integer $tag */
    public $tag;
    /** @var integer $updated */
    public $updated;
}
class Phpbb3_topics {
    /** @var integer $topic_id */
    public $topic_id;
    /** @var integer $forum_id */
    public $forum_id;
    /** @var integer $icon_id */
    public $icon_id;
    /** @var integer $topic_attachment */
    public $topic_attachment;
    /** @var integer $topic_approved */
    public $topic_approved;
    /** @var integer $topic_reported */
    public $topic_reported;
    /** @var string $topic_title */
    public $topic_title;
    /** @var integer $topic_poster */
    public $topic_poster;
    /** @var integer $topic_time */
    public $topic_time;
    /** @var integer $topic_time_limit */
    public $topic_time_limit;
    /** @var integer $topic_views */
    public $topic_views;
    /** @var integer $topic_replies */
    public $topic_replies;
    /** @var integer $topic_replies_real */
    public $topic_replies_real;
    /** @var integer $topic_status */
    public $topic_status;
    /** @var integer $topic_type */
    public $topic_type;
    /** @var integer $topic_first_post_id */
    public $topic_first_post_id;
    /** @var string $topic_first_poster_name */
    public $topic_first_poster_name;
    /** @var string $topic_first_poster_colour */
    public $topic_first_poster_colour;
    /** @var integer $topic_last_post_id */
    public $topic_last_post_id;
    /** @var integer $topic_last_poster_id */
    public $topic_last_poster_id;
    /** @var string $topic_last_poster_name */
    public $topic_last_poster_name;
    /** @var string $topic_last_poster_colour */
    public $topic_last_poster_colour;
    /** @var string $topic_last_post_subject */
    public $topic_last_post_subject;
    /** @var integer $topic_last_post_time */
    public $topic_last_post_time;
    /** @var integer $topic_last_view_time */
    public $topic_last_view_time;
    /** @var integer $topic_moved_id */
    public $topic_moved_id;
    /** @var integer $topic_bumped */
    public $topic_bumped;
    /** @var integer $topic_bumper */
    public $topic_bumper;
    /** @var string $poll_title */
    public $poll_title;
    /** @var integer $poll_start */
    public $poll_start;
    /** @var integer $poll_length */
    public $poll_length;
    /** @var integer $poll_max_options */
    public $poll_max_options;
    /** @var integer $poll_last_vote */
    public $poll_last_vote;
    /** @var integer $poll_vote_change */
    public $poll_vote_change;
}
class Phpbb3_topics_posted {
    /** @var integer $user_id */
    public $user_id;
    /** @var integer $topic_id */
    public $topic_id;
    /** @var integer $topic_posted */
    public $topic_posted;
}
class Phpbb3_topics_track {
    /** @var integer $user_id */
    public $user_id;
    /** @var integer $topic_id */
    public $topic_id;
    /** @var integer $forum_id */
    public $forum_id;
    /** @var integer $mark_time */
    public $mark_time;
}
class Phpbb3_topics_watch {
    /** @var integer $topic_id */
    public $topic_id;
    /** @var integer $user_id */
    public $user_id;
    /** @var integer $notify_status */
    public $notify_status;
}
class Phpbb3_trolls {
    /** @var integer $troll_id */
    public $troll_id;
    /** @var integer $user_id */
    public $user_id;
}
class Phpbb3_user_group {
    /** @var integer $group_id */
    public $group_id;
    /** @var integer $user_id */
    public $user_id;
    /** @var integer $group_leader */
    public $group_leader;
    /** @var integer $user_pending */
    public $user_pending;
}
class Phpbb3_users {
    /** @var integer $user_id */
    public $user_id;
    /** @var integer $user_type */
    public $user_type;
    /** @var integer $group_id */
    public $group_id;
    /** @var string $user_permissions */
    public $user_permissions;
    /** @var integer $user_perm_from */
    public $user_perm_from;
    /** @var string $user_ip */
    public $user_ip;
    /** @var integer $user_regdate */
    public $user_regdate;
    /** @var string $username */
    public $username;
    /** @var string $username_clean */
    public $username_clean;
    /** @var string $user_password */
    public $user_password;
    /** @var integer $user_passchg */
    public $user_passchg;
    /** @var integer $user_pass_convert */
    public $user_pass_convert;
    /** @var string $user_email */
    public $user_email;
    /** @var integer $user_email_hash */
    public $user_email_hash;
    /** @var string $user_birthday */
    public $user_birthday;
    /** @var integer $user_lastvisit */
    public $user_lastvisit;
    /** @var integer $user_lastmark */
    public $user_lastmark;
    /** @var integer $user_lastpost_time */
    public $user_lastpost_time;
    /** @var string $user_lastpage */
    public $user_lastpage;
    /** @var string $user_last_confirm_key */
    public $user_last_confirm_key;
    /** @var integer $user_last_search */
    public $user_last_search;
    /** @var integer $user_warnings */
    public $user_warnings;
    /** @var integer $user_last_warning */
    public $user_last_warning;
    /** @var integer $user_login_attempts */
    public $user_login_attempts;
    /** @var integer $user_inactive_reason */
    public $user_inactive_reason;
    /** @var integer $user_inactive_time */
    public $user_inactive_time;
    /** @var integer $user_posts */
    public $user_posts;
    /** @var string $user_lang */
    public $user_lang;
    /** @var float $user_timezone */
    public $user_timezone;
    /** @var integer $user_dst */
    public $user_dst;
    /** @var string $user_dateformat */
    public $user_dateformat;
    /** @var integer $user_style */
    public $user_style;
    /** @var integer $user_rank */
    public $user_rank;
    /** @var string $user_colour */
    public $user_colour;
    /** @var integer $user_new_privmsg */
    public $user_new_privmsg;
    /** @var integer $user_unread_privmsg */
    public $user_unread_privmsg;
    /** @var integer $user_last_privmsg */
    public $user_last_privmsg;
    /** @var integer $user_message_rules */
    public $user_message_rules;
    /** @var integer $user_full_folder */
    public $user_full_folder;
    /** @var integer $user_emailtime */
    public $user_emailtime;
    /** @var integer $user_topic_show_days */
    public $user_topic_show_days;
    /** @var string $user_topic_sortby_type */
    public $user_topic_sortby_type;
    /** @var string $user_topic_sortby_dir */
    public $user_topic_sortby_dir;
    /** @var integer $user_post_show_days */
    public $user_post_show_days;
    /** @var string $user_post_sortby_type */
    public $user_post_sortby_type;
    /** @var string $user_post_sortby_dir */
    public $user_post_sortby_dir;
    /** @var integer $user_notify */
    public $user_notify;
    /** @var integer $user_notify_pm */
    public $user_notify_pm;
    /** @var integer $user_notify_type */
    public $user_notify_type;
    /** @var integer $user_allow_pm */
    public $user_allow_pm;
    /** @var integer $user_allow_viewonline */
    public $user_allow_viewonline;
    /** @var integer $user_allow_viewemail */
    public $user_allow_viewemail;
    /** @var integer $user_allow_massemail */
    public $user_allow_massemail;
    /** @var integer $user_options */
    public $user_options;
    /** @var string $user_avatar */
    public $user_avatar;
    /** @var integer $user_avatar_type */
    public $user_avatar_type;
    /** @var integer $user_avatar_width */
    public $user_avatar_width;
    /** @var integer $user_avatar_height */
    public $user_avatar_height;
    /** @var string $user_sig */
    public $user_sig;
    /** @var string $user_sig_bbcode_uid */
    public $user_sig_bbcode_uid;
    /** @var string $user_sig_bbcode_bitfield */
    public $user_sig_bbcode_bitfield;
    /** @var string $user_from */
    public $user_from;
    /** @var string $user_icq */
    public $user_icq;
    /** @var string $user_aim */
    public $user_aim;
    /** @var string $user_yim */
    public $user_yim;
    /** @var string $user_msnm */
    public $user_msnm;
    /** @var string $user_jabber */
    public $user_jabber;
    /** @var string $user_website */
    public $user_website;
    /** @var string $user_occ */
    public $user_occ;
    /** @var string $user_interests */
    public $user_interests;
    /** @var string $user_actkey */
    public $user_actkey;
    /** @var string $user_newpasswd */
    public $user_newpasswd;
    /** @var string $user_form_salt */
    public $user_form_salt;
    /** @var integer $user_new */
    public $user_new;
    /** @var integer $user_reminded */
    public $user_reminded;
    /** @var integer $user_reminded_time */
    public $user_reminded_time;
    /** @var integer $ad_owner */
    public $ad_owner;
    /** @var integer $user_mchat_index */
    public $user_mchat_index;
    /** @var integer $user_mchat_sound */
    public $user_mchat_sound;
    /** @var integer $user_mchat_stats_index */
    public $user_mchat_stats_index;
    /** @var integer $user_mchat_topics */
    public $user_mchat_topics;
    /** @var integer $user_mchat_avatars */
    public $user_mchat_avatars;
    /** @var string|null $user_facebook_id */
    public $user_facebook_id;
}
class Phpbb3_warnings {
    /** @var integer $warning_id */
    public $warning_id;
    /** @var integer $user_id */
    public $user_id;
    /** @var integer $post_id */
    public $post_id;
    /** @var integer $log_id */
    public $log_id;
    /** @var integer $warning_time */
    public $warning_time;
}
class Phpbb3_words {
    /** @var integer $word_id */
    public $word_id;
    /** @var string $word */
    public $word;
    /** @var string $replacement */
    public $replacement;
}
class Phpbb3_zebra {
    /** @var integer $user_id */
    public $user_id;
    /** @var integer $zebra_id */
    public $zebra_id;
    /** @var integer $friend */
    public $friend;
    /** @var integer $foe */
    public $foe;
}
```