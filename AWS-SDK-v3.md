S3Client
```php
//S3Client

      $s3Client = new S3Client([
        'version'=>'latest',
        'region'=>'us-west-2',
        'http'=>[
          'verify'=>'/path/to/my/cert.pem'
        ],
        'credentials'=>[
            'key'=>'my-access-key-id',
            'secret'=>'my-secret-access-key',
        ],
      ]);

```

CloudFrontClient
```php
use Aws\CloudFront\CloudFrontClient;

$cloudfronturl = "https://cloudfronturl.of.app.com";
$bucket ="s3bucket";
$resourceKey= $bucket."/path/to/resource.png";
$customPolicy = ""; //as set by cloudfront;

$cloudFront = new CloudFrontClient([
    'region'  => 'us-west-2',
    'version' => 'latest'
]);

$signedUrlCustomPolicy = $cloudFront->getSignedUrl([
    'url'    => $cloudfronturl. '/' . $resourceKey,
    'policy' => $customPolicy,
    'private_key' => '/path/to/your/cloudfront-private-key.pem',
    'key_pair_id' => '<cloudfront key pair id>'
]);
```