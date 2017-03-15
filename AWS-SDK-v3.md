S3Client
```php
//S3Client
```

CloudFrontClient
```php
use Aws\CloudFront\CloudFrontClient;

$cloudFront = new CloudFrontClient([
    'region'  => 'us-west-2',
    'version' => '2014-11-06'
]);
$cloudfronturl = "https://cloudfronturl.of.app.com";
$bucket ="s3bucket";
$resourceKey= $bucket."/path/to/resource.png";
```