# Stored data

Every order made through one of the modules payment methods store the response data, when successfull, in the `additional_information` order field.

This way, it is possible to access this data at any moment through the `getAdditionalInformation` method, from the Order Model, using `transaction_data` as a parameter. E.g.:

```
...
$order = $this->_orderRepository->get($orderId);
print_r($order->getAdditionalInformation('transaction_data'));
```

Output example:

```
Array
(
    [payment] => Array
        (
            [hash] => 5b0c4c71e53512b2633b3572cc73ac459f2d9e400f08ff1a
            [pin] => 021153666
            [country] => br
            [merchant_payment_code] => 000000327_1527532654
            [order_number] => 000000327
            [status] => CO
            [status_date] => 2018-05-28 18:37:36
            [open_date] => 2018-05-28 18:37:36
            [confirm_date] => 2018-05-28 18:37:36
            [transfer_date] =>
            [amount_br] => 165.63
            [amount_ext] => 50.00
            [amount_iof] => 0.63
            [currency_rate] => 3.3000
            [currency_ext] => USD
            [due_date] => 2018-05-31
            [instalments] => 1
            [payment_type_code] => visa
            [details] => Array
                (
                    [billing_descriptor] =>
                )

            [transaction_status] => Array
                (
                    [acquirer] => EBANX
                    [code] => OK
                    [description] => Sandbox - Test credit card, transaction captured
                    [authcode] => 79634
                )

            [pre_approved] => 1
            [capture_available] =>
            [user_value_1] => from_magento2
            [user_value_3] => 1.0.0
            [user_value_5] => Benjamin
            [token_available] => 1
            [token] => 68f1676beb01c099a7cc9de65f434268d3af5ea557777913c5258738f71961b5a0deff8666852668bed381ab4a64ab72356db3f2f0606f63e1f8e14de833b325
            [masked_card_number] => 411111xxxxxx1111
        )

    [status] => SUCCESS
)
```