JSON vs MultiPart
```php
      $header = Yii::$app->request->headers;
      $ct = Yii::$app->request->getContentType();
      if($ct=='application/json'){
         $params = Yii::$app->request->getRawBody();
        $params =Json::decode($params);
      }else{
         $params = Yii::$app->request->post();
         $file = $_FILES['file'];
         $params['media']= $file;
      }
      return ['ct'=>$ct, 'params'=>$params];
```