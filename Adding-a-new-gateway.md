# Steps to add a new gateway:

Just follow these steps replacing {method} and {Method}. Also, remember to commit whenever you finish a step.

## Checkout

1. Add it to `etc/config.xml` like this:

	```xml
	<ebanx_{method}>
	    <active>1</active>
	    <model>EbanxPayments{Method}Facade</model>
	    <title>{Method}</title>
	    <benjamin_gateway>{method}</benjamin_gateway>
	    <allowspecific>0</allowspecific>
	    <sort_order>1</sort_order>
	    <payment_action>authorize</payment_action>
	    <is_gateway>1</is_gateway>
	    <can_use_checkout>1</can_use_checkout>
	    <can_authorize>1</can_authorize>
	    <can_capture>1</can_capture>
	    <can_capture_partial>1</can_capture_partial>
	    <can_use_internal>1</can_use_internal>
	    <can_refund_partial_per_invoice>1</can_refund_partial_per_invoice>
	    <can_refund>1</can_refund>
	    <can_void>1</can_void>
	    <can_cancel>1</can_cancel>
	    <group>ebanx</group>
	</ebanx_{method}>
	```

1. Define its commands and pools in `etc/config.xml`:

	```xml
	<virtualType name="EbanxPayments{Method}Facade" type="Magento\Payment\Model\Method\Adapter">
	    <arguments>
	        <argument name="code" xsi:type="const">Ebanx\Payments\Model\Ui\Ebanx{Method}ConfigProvider::CODE</argument>
	        <argument name="formBlockType" xsi:type="string">Ebanx\Payments\Block\Form\{Method}</argument>
	        <argument name="infoBlockType" xsi:type="string">Ebanx\Payments\Block\Info\{Method}</argument>
	        <argument name="valueHandlerPool" xsi:type="object">EbanxPayments{Method}ValueHandlerPool</argument>
	        <argument name="validatorPool" xsi:type="object">EbanxPayments{Method}ValidatorPool</argument>
	        <argument name="commandPool" xsi:type="object">EbanxPayments{Method}CommandPool</argument>
	    </arguments>
	</virtualType>
	
	<virtualType name="EbanxPayments{Method}ValueHandlerPool" type="Magento\Payment\Gateway\Config\ValueHandlerPool">
	    <arguments>
	        <argument name="handlers" xsi:type="array">
	            <item name="default" xsi:type="string">EbanxPayments{Method}ConfigValueHandler</item>
	        </argument>
	    </arguments>
	</virtualType>
	
	<virtualType name="EbanxPayments{Method}ConfigValueHandler" type="Magento\Payment\Gateway\Config\ConfigValueHandler">
	    <arguments>
	        <argument name="configInterface" xsi:type="object">EbanxPayments{Method}Config</argument>
	    </arguments>
	</virtualType>
	
	<virtualType name="EbanxPayments{Method}Config" type="Magento\Payment\Gateway\Config\Config">
        <arguments>
            <argument name="methodCode" xsi:type="const">Ebanx\Payments\Model\Ui\Ebanx{Method}ConfigProvider::CODE</argument>
        </arguments>
    </virtualType>
    
    <virtualType name="EbanxPayments{Method}CommandPool" type="Magento\Payment\Gateway\Command\CommandPool">
        <arguments>
            <argument name="commands" xsi:type="array">
                <item name="authorize" xsi:type="string">EbanxPayments{Method}AuthorizeCommand</item>
                <item name="capture" xsi:type="string">EbanxPaymentsCaptureCommand</item>
                <item name="void" xsi:type="string">EbanxPaymentsCancelCommand</item>
                <item name="refund" xsi:type="string">EbanxPaymentsRefundCommand</item>
                <item name="cancel" xsi:type="string">EbanxPaymentsCancelCommand</item>
            </argument>
        </arguments>
    </virtualType>
    
    <virtualType name="EbanxPayments{Method}AuthorizeCommand" type="Magento\Payment\Gateway\Command\GatewayCommand">
        <arguments>
            <argument name="requestBuilder" xsi:type="object">EbanxPayments{Method}AuthorizeRequest</argument>
            <argument name="transferFactory" xsi:type="object">Ebanx\Payments\Gateway\Http\TransferFactory</argument>
            <argument name="client" xsi:type="object">Ebanx\Payments\Gateway\Http\Client\{Method}TransactionAuthorization</argument>
            <argument name="handler" xsi:type="object">EbanxPayments{Method}ResponseHandlerComposite</argument>
        </arguments>
    </virtualType>
    
    <virtualType name="EbanxPayments{Method}AuthorizeRequest" type="Magento\Payment\Gateway\Request\BuilderComposite">
        <arguments>
            <argument name="builders" xsi:type="array">
                <item name="customer" xsi:type="string">Ebanx\Payments\Gateway\Request\CustomerDataBuilder</item>
                <item name="address" xsi:type="string">Ebanx\Payments\Gateway\Request\AddressDataBuilder</item>
                <item name="payment" xsi:type="string">Ebanx\Payments\Gateway\Request\PaymentDataBuilder</item>
                <item name="items" xsi:type="string">Ebanx\Payments\Gateway\Request\ItemsDataBuilder</item>
                <item name="transaction" xsi:type="string">Ebanx\Payments\Gateway\Request\{Method}AuthorizationDataBuilder</item>
            </argument>
        </arguments>
    </virtualType>
    
    <virtualType name="EbanxPayments{Method}ResponseHandlerComposite" type="Magento\Payment\Gateway\Response\HandlerChain">
        <arguments>
            <argument name="handlers" xsi:type="array">
                <item name="payment_details" xsi:type="string">Ebanx\Payments\Gateway\Response\PaymentAuthorisationDetailsHandler</item>
                <item name="payment_comments" xsi:type="string">Ebanx\Payments\Gateway\Response\PaymentCommentHistoryHandler</item>
            </argument>
        </arguments>
    </virtualType>
    
    <virtualType name="EbanxPayments{Method}ValidatorPool" type="Magento\Payment\Gateway\Validator\ValidatorPool">
        <arguments>
            <argument name="validators" xsi:type="array">
                <item name="country" xsi:type="string">Ebanx{Method}CountryValidator</item>
            </argument>
        </arguments>
    </virtualType>
    
    <virtualType name="Ebanx{Method}CountryValidator" type="Ebanx\Payments\Gateway\Validator\CountryValidator">
        <arguments>
            <argument name="config" xsi:type="object">EbanxPayments{Method}Config</argument>
        </arguments>
    </virtualType>
	```
	
	You can change the class on this line to a DataBuilder that already exists.
	
	```xml
	<item name="transaction" xsi:type="string">Ebanx\Payments\Gateway\Request\{Method}AuthorizationDataBuilder</item>
	```
	
	Or, if you need custom information to be sent to benjamin, you can create a new class `Gateway/Request/{Method}AuthorizationDataBuilder.php` following this example:
	
	```php
	<?php
    namespace Ebanx\Payments\Gateway\Request;

    class {Method}AuthorizationDataBuilder implements BuilderInterface
    {
        /**
         * @param array $buildSubject
         * @return mixed
         */
        public function build(array $buildSubject)
        {
            return [
                'key' => 'value',
            ];
        }
    }
	```

1. Create its Config Provider: `Model/Ui/Ebanx{Method}ConfigProvider.php`

	```php
	<?php
	namespace Ebanx\Payments\Model\Ui;
	
	use Magento\Checkout\Model\ConfigProviderInterface;
	
	class Ebanx{Method}ConfigProvider implements ConfigProviderInterface
	{
	
	    const CODE = 'ebanx_{method}';
	
	    /**
	     * @return array
	     */
	    public function getConfig()
	    {
	        return [];
	    }
	}
	```
	
1. Create the payment method KO component in `view/frontend/web/js/view/payment/method-renderer/ebanx-{method}.js`:

	```js
	/*browser:true*/
	/*global define*/
	define(
	  [
	    'Magento_Checkout/js/view/payment/default'
	  ],
	  function (Component) {
	    'use strict';
	    return Component.extend({
	      defaults: {
	        template: 'Ebanx_Payments/payment/ebanx_{method}'
	      }
	    });
	  }
	);
	```

1. Push its component to the component list in `view/frontend/web/js/view/payment/method-renderer.js`:

	```js
	rendererList.push(
	    {
	        type: 'ebanx_{method}',
	        component: 'Ebanx_Payments/js/view/payment/method-renderer/ebanx-{method}'
	    }
	);
	```
	
1. Create method's template: `view/frontend/web/template/payment/ebanx_{method}.html`

	```html
    <div class="payment-method" data-bind="css: {'_active': (getCode() == isChecked())}">
        <div class="payment-method-title field choice">
            <input type="radio"
                   name="payment[method]"
                   class="radio"
                   data-bind="attr: {'id': getCode()}, value: getCode(), checked: isChecked, click: selectPaymentMethod, visible: isRadioButtonVisible()"/>
            <label data-bind="attr: {'for': getCode()}" class="label"><span data-bind="text: getTitle()"></span></label>
        </div>
        <div class="payment-method-content">
            <!-- ko foreach: getRegion('messages') -->
            <!-- ko template: getTemplate() --><!-- /ko -->
            <!--/ko-->
            <div class="payment-method-billing-address">
                <!-- ko foreach: $parent.getRegion(getBillingAddressFormName()) -->
                <!-- ko template: getTemplate() --><!-- /ko -->
                <!--/ko-->
            </div>
    
            <div class="checkout-agreements-block">
                <!-- ko foreach: $parent.getRegion('before-place-order') -->
                <!-- ko template: getTemplate() --><!-- /ko -->
                <!--/ko-->
            </div>
            <div class="actions-toolbar">
                <div class="primary">
                    <button class="action primary checkout"
                            type="submit"
                            data-bind="
                            click: placeOrder,
                            attr: {title: $t('Place Order')},
                            css: {disabled: !isPlaceOrderActionAllowed()},
                            enable: (getCode() == isChecked())
                            "
                            disabled>
                        <span data-bind="i18n: 'Place Order'"></span>
                    </button>
                </div>
            </div>
        </div>
    </div>
	```

1. Require the billing address for the method's layout on `view/frontend/layout/checkout_index_index.xml`:

	```xml
    <item name="ebanx_{method}" xsi:type="array">
        <item name="isBillingAddressRequired" xsi:type="boolean">true</item>
    </item>
	```

1. Flush the cash, upgrade the installation and compile the dependency injection:

	```bash
	magento cache:flush
	magento setup:upgrade
	magento setup:di:compile
	```	

	You should now see the new method on checkout page.
	If it is not showing up,
	check if it is available on benjamin and if
	the country on the billing address is the right one.
	
1. Create a Transaction Authorization in `Gateway/Http/Client/{Method}TransactionAuthorization.php`

	`// TODO: Abstract this logic to make it easy to create a new gateway`

## Info Block

1. Create the Block class on `Block/Info/{Method}.php`:

	```php
	<?php
	namespace Ebanx\Payments\Block\Info;
	
	class {Method} extends AbstractInfo
	{
	    /**
	     * @var String
	     */
	    protected $_template = 'Ebanx_Payments::info/ebanx_{method}.phtml';
	}
	```

1. Create the template files:

	1. `view/frontend/templates/info/ebanx_{method}.phtml`
	2. `view/adminhtml/templates/info/ebanx_{method}.phtml`

## Thank You Page	

1. Add new method thank you page the the children of the success page in `view/frontend/layout/checkout_onepage_success.xml`:

	```xml
	<block class="Ebanx\Payments\Block\Success\{Method}" name="ebanx.success.payment.{method}"
       as="ebanx_{method}" template="checkout/success/{method}.phtml"/>
	```

1. Create the block's class for the new payment method: `Block/Success/{Method}.php`. This can be an empty class and you can add any method or property you want to use on the success page.

1. Create its layout file: `view/frontend/templates/checkout/success/{method}.phtml` with anything you want to be displayed on the success page.
