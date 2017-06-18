### Code code reject 301 
đường dẫn: /public_html/wp-content/themes/Newsmag/header.php

`global $wp, $wpdb;`
    `$current_url = add_query_arg($wp->query_string, '', home_url($wp->request)); `
	`$check_url = explode('=', $current_url);  `
	`$domain_news = 'http://wordpresstonuke.my:8080/vi/news';  `
	`if(sizeof($check_url) ==  2){   `
	     `$check_cat = explode('?', $check_url[0]);   `
	     `if($check_cat[1] == 'category_name') `
	      `{       `
	       `wp_redirect($domain_news . '/'.$check_url[1].'/', 301);    `
          `}    `
	      `elseif($check_cat[1] == 'name') {  `
	       `$result = $wpdb->get_row('SELECT slug, t2.id FROM `wp_term_relationships` t1, wp_posts t2, wp_terms t3, wp_term_taxonomy t4 WHERE t1.`object_id` = t2.id AND t1.`term_taxonomy_id` = t4.term_taxonomy_id AND t3.term_id = t4.term_id AND `post_title` = "'.get_the_title().'" AND `post_status`="publish" LIMIT 1');  `
	      `wp_redirect($domain_news . '/'.$result->slug.'/'.$check_url[1].'-'.$result->id.'.html', 301);   `
	      `}     `
	`}`
