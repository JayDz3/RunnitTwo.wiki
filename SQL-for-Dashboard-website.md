```
Config.php

<?php

$config = array(
 'SERVERNAME' => 'localhost',
 'DB_USERNAME' => 'id3848904_jaydz3',
 'DB_PASSWORD' => 'Industrial1!',
 'DATABASE' => 'id3848904_dashboard',
 'CHARSET' => 'utf8mb4'
);
?>
```
```
Get User by Password

<?php

require_once('config.php');

$host = $config['SERVERNAME'];
$dbname = $config['DATABASE'];
$charset = $config['CHARSET'];
$db_username = $config['DB_USERNAME'];
$db_password = $config['DB_PASSWORD'];

$pdo = new PDO("mysql:host=$host;dbname=$dbname;charset=$charset",  $db_username, $db_password );
$pdo->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);

$form = file_get_contents("php://input");
if (!$form) {
    exit("No password posted. redirect");
    $pdo = null;
};

$sql = "SELECT * FROM dbusers WHERE password = :password";
$stmt = $pdo->prepare($sql);
$stmt->bindParam(':password', $form);
$stmt->execute();
$obj = $stmt->fetchObject();
    echo json_encode($obj);
    
    $pdo = null;
    $stmt = null;
    $obj = null;
    
?>
```
```
Get User ID by Password and email

<?php

ini_set('display_errors', 0);
ini_set('log_errors', 1);
require_once('config.php');


$host = $config['SERVERNAME'];
$dbname = $config['DATABASE'];
$charset = $config['CHARSET'];
$db_username = $config['DB_USERNAME'];
$db_password = $config['DB_PASSWORD'];

$pdo = new PDO("mysql:host=$host;dbname=$dbname;charset=$charset",  $db_username, $db_password );
$pdo->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);

$form = file_get_contents("php://input");
if (!$form) {
    exit("No password posted. redirect");
};

$request = json_decode($form);

$pw = $request->pw;
$email = $request->email;

$stmt = $pdo->prepare('SELECT id FROM dbusers WHERE password = :pw AND email = :email');
$stmt->execute(['pw' => $pw, 'email' => $email]);
$obj = $stmt->fetchObject();
  echo json_encode($obj);
  
    $pdo = null;
    $stmt = null;
    $obj = null;
    
?>
```
```
Join User email and Order Id's

<?php

require_once('config.php');

$host = $config['SERVERNAME'];
$dbname = $config['DATABASE'];
$charset = $config['CHARSET'];
$db_username = $config['DB_USERNAME'];
$db_password = $config['DB_PASSWORD'];

$pdo = new PDO("mysql:host=$host;dbname=$dbname;charset=$charset",  $db_username, $db_password );
$pdo->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);

$form = file_get_contents("php://input");
$request = json_decode($form);
if(!$request) {
    exit("No active request");
    $pdo = null;
};

$stmt = $pdo->prepare('
SELECT dbusers.email, user_orders.orderid 
FROM dbusers 
LEFT JOIN user_orders 
ON dbusers.id = user_orders.id 
ORDER BY dbusers.email');

$stmt->execute();
$obj = $stmt->fetchAll(PDO::FETCH_OBJ);
    echo json_encode($obj);
    
    $pdo = null;
    $stmt = null;
    $request = null;
?>
```
```
Set User in User table
<?php

require_once('config.php');

$host = $config['SERVERNAME'];
$dbname = $config['DATABASE'];
$charset = $config['CHARSET'];
$db_username = $config['DB_USERNAME'];
$db_password = $config['DB_PASSWORD'];

$pdo = new PDO("mysql:host=$host;dbname=$dbname;charset=$charset",  $db_username, $db_password );
$pdo->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);

$form = file_get_contents("php://input");
$request = json_decode($form);
if(!$request) {
    exit("No active request");
    $pdo = null;
};

$pushid = $request->pushid;
$firstname = $request->firstname;
$lastname = $request->lastname;
$email = $request->email;
$password = $request->password;
$isadmin = $request->isadmin;


$sql = "INSERT INTO dbusers (pushid, firstname, lastname, email, password, isadmin)
VALUES (:pushid, :firstname, :lastname, :email, :password, :isadmin)";
$stmt = $pdo->prepare( $sql );
$stmt->execute([':pushid' => $pushid, ':firstname' => $firstname, ':lastname' => $lastname, ':email' => $email, 
    ':password' => $password, ':isadmin' => $isadmin] );
    echo json_encode($request);
    
    $pdo = null;
    $stmt = null;

?>
```
```
Add User order to user orders Table

<?php

require_once('config.php');

$host = $config['SERVERNAME'];
$dbname = $config['DATABASE'];
$charset = $config['CHARSET'];
$db_username = $config['DB_USERNAME'];
$db_password = $config['DB_PASSWORD'];

$pdo = new PDO("mysql:host=$host;dbname=$dbname;charset=$charset",  $db_username, $db_password );
$pdo->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);

$form = file_get_contents("php://input");
$request = json_decode($form);
if(!$request) {
    exit("No active request");
    $pdo = null;
};

$id = $request->id;
$amount = $request->amount;
$timestamp = $request->timestamp;

$sql = 'CREATE TABLE IF NOT EXISTS user_orders(
 orderid INT(12) UNSIGNED NOT NULL AUTO_INCREMENT,
 PRIMARY KEY(orderid),
 id INT(12) UNSIGNED NOT NULL,
 amount FLOAT(6),
 timestamp DATETIME
);
INSERT INTO user_orders (id, amount, timestamp)
VALUES (:id, :amount, :timestamp)';
$stmt = $pdo->prepare( $sql );
$stmt->execute([':id' => $id, ':amount' => $amount, ':timestamp' => $timestamp] );
    echo json_encode($request);

    $pdo = null;
    $stmt = null;
    $request = null;

?>
```