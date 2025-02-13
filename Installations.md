# Composer Install

```cli
composer require reactmore-tech/mayar-headless-api
```

# Init Config
```php
require 'vendor/autoload.php';

$mayarId = new \ReactMoreTech\MayarHeadlessAPI\MayarProvider();
$mayarId->setProduction(false);
$mayarId->apiToken("xxxx");
$mayarId->webhookToken("xxxxxx");
```


# Method WebhookServices For example
```php
var_dump($mayarId->webhookServices()->getWebhookHistory());
var_dump($mayarId->webhookServices()->setWebhookURL('https://example.mayar.com'));
var_dump($mayarId->webhookServices()->testWebhookURL('https://example.mayar.com'));
```

