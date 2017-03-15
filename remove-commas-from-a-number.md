
```php
public function($number="1,000,000.25"){
	$temp = str_replace( ',', '', $number );
	$result = floatval($temp);
	return $result;
}
```