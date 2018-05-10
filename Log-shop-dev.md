
// index.php Hiện lỗi trong be
* define('DEVICE_ENV', 1);
* ini_set('display_errors', 1);
* ini_set('display_startup_errors', 1);
* error_reporting(E_ALL);

// product\config\application.config.php
* 'modules' => array(
*         'Ecommer',
*         'User',
*         'Server',
*         'Retailer',
* 		'Connection',
* 		'Helper',
*         'ErrorHandle',
*     ),