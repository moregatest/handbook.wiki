開發nodejs的程式 最好是建立project
建立project的方式
```shell
#建立目錄
mkdir project1
#進入目錄
cd project1
#建立專案相關結構
npm init
```

然後 就可以安裝 project相關的類庫 ex:
```shell
npm install proxy-lists --save
```
```php
<?php
	$dsn = new PDO('sqlite:/xampp/htdocs/db_en.sqlite3');
	function getRows($SQL){
		global $dsn;
		$st = $dsn->prepare($SQL);
		$st->execute();
		$rows = $st->fetchAll(PDO::FETCH_COLUMN, 0);
		return $rows;		
	}
	
	function get($SQL,$ID){
		global $dsn;
		$result = $dsn->prepare($SQL);
		$result->execute();
		$res = $result->fetchAll(PDO::FETCH_ASSOC);
		return $res;
	}
	
	function executeSQL($sql,$params){
		global $dsn;
		if(empty($sql)){
			echo '$sql is either 0, or not set at all';
		}
		$strinfo = substr_count($sql,'?');
		$arrcount = count($params);
		//var_dump($strinfo,$arrcount);
		if ($strinfo == $arrcount){
			$st = $dsn->prepare($sql);
			$st->execute($params);
			//var_dump($params);
			$rows = $st->fetchAll(PDO::FETCH_ASSOC);
			//var_dump($rows);
			return $rows;
		}else{
			return false;
		}
	}
	
	function get1($SQL="",$params=""){
		global $dsn;		
		if($SQL=='')
		if ($sql = $SQL || 'get' && $id = $ID || 'get'){
			$sql = $id = 1;
				$result = $dsn->prepare($SQL);
				$result->execute(array($ID));
				$res = $result->fetchAll(PDO::FETCH_ASSOC);
				return $res;
		}else{
			echo "Error";
			return false;
		}
	}
/**
呼叫方式
 db::$con;
 db::getConnect($dns);
 db::execcuteSQL($sql,$params);
*/	
 
 class db{
	 /** @var PDO $con 資料庫連線*/
	 private static $con;
	 private static $dsn;
	 public static function getConnect($dsn=''){		
			if(! self::$con instanceof PDO){			
				self::$dsn = $dsn;
				self::$con = new PDO(self::$dsn);
			}
			return self::$con;
	 }
	 /**
	 db::execcuteSQL("select * from category where id=?",'sqlite:/xampp/htdocs/db_en.sqlite3',array('xxx_123'));
	 */
	 public static function execcuteSQL($sql,$params){			  
//		self::$con = self::getConnect();
		if(empty($sql)){
			echo '$sql is either 0, or not set at all';
		}
		$strinfo = substr_count($sql,'?');
		$arrcount = count($params);
		//var_dump($strinfo,$arrcount);
		if ($strinfo == $arrcount){
			$st = self::$con->prepare($sql);
			$st->execute($params);
			//var_dump($params);
			$rows = $st->fetchAll(PDO::FETCH_ASSOC);
			//var_dump($rows);
			return $rows;
		}else{
			return false;
		}	  
	 }
 }
?>
```