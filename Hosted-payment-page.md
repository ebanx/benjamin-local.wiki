You may also choose to redirect the user to our hosted payment page:
<url and image pending>

To do that use the `hosted` gateway:
```
$request = new Request([
    'country' => Country::ARGENTINA, // Customer's country
    'email' => 'john.doe@someserver.tld', // Customer's email
    'amount' => 25.00, // Amount in your website's currency (the one set in $config)
    'merchantPaymentCode' => $controlCode, // Your own transaction control code for this payment (must be unique)
    'name' => 'Customer', // Customer's name (optional)
    'orderNumber' => $orderId, // Your own order control code (optional)
    'type' => 'potatoes', // Payment type code based on EBANX's API used for restricting payment methods (optional, don't change unless you know what you are doing)
    'maxInstalments' => 36, // Number of maximum credit card instalments allowed if customer chooses credit card (optional)
    'minInstalments' => 1, // Number of minimum credit card instalments allowed if customer chooses credit card (optional)
    'userValues' => [] // Your custom values to be passed in every http request, up to 4 strings
]);
EBANX($config)->hosted()->create($request);
```

This will give you the following raw response:
```
Array
(
    [payment] => Array
        (
            [hash] => <paymenthashgoeshere>
            [pin] => 000000000
            [merchant_payment_code] => PAYMENT_ONE
            [order_number] => 1001
            [status] => OP
            [status_date] => 
            [open_date] => 2018-01-01 00:00:00
            [confirm_date] => 
            [transfer_date] => 
            [amount_br] => 10.04
            [amount_ext] => 10
            [amount_iof] => 0.04
            [amount_usd] => 2.89
            [currency_rate_usd] => 3.4555
            [currency_rate] => 1
            [currency_ext] => BRL
            [due_date] => 2018-01-03
            [instalments] => 1-12
            [payment_type_code] => _all
            [pre_approved] => 
            [capture_available] => 
            [customer] => 
        )

    [redirect_url] => https://checkout.ebanx.com/checkout?hash=<paymenthashgoeshere>
    [status] => SUCCESS
)
```

Using the `redirect_url` key you can send your customers to our closed checkout environment.

