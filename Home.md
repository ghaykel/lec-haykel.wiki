Welcome to the lec-haykel wiki!

https://junaidbhura.com/make-polylang-wordpress-plugin-copy-the-content-from-the-original-post/

//changer custom login
function custom_login_logo() {
?>
	<style type="text/css">
		body.login div#login h1 a {
		background-image: url(http://www.lecspartners.com/wp-content/themes/lec/assets/img/svg/logo.svg);
		padding-bottom: 110px;
		height: 100%;
		width: 100%;
		background-size: initial;
		}
	</style>
<?php
} add_action( 'login_enqueue_scripts', 'custom_login_logo' );

pll_register_string( 'NOTRE APPROCHE', 'NOTRE APPROCHE' );


pll_register_string( '', '' );
pll_register_string( '', '' );
pll_register_string( '', '' );
