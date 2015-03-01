1. Enable alsoviewed block in product additional information container from backend configuration.
2. The block should appear below the Argento tabs.
3. To move block inside of the tabs, you need to add the following
layout xml update to the `custom.xml` file of your theme:

 ```xml
    <catalog_product_view>
        <reference name="product.info.additional">
            <action method="unsetChild"><name>alsoviewed.collateral.wrapper</name></action>
        </reference>
        <reference name="product.info.tabs">
            <action method="addTab" translate="title" module="alsoviewed" ifconfig="alsoviewed/content/enabled">
                <alias>alsoviewed.collateral.wrapper</alias>
                <title><![CDATA[You may also like]]></title>
            </action>
        </reference>
    </catalog_product_view>
 ```