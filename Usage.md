## Configuration
Navigate to the `System > Configuration > Catalog > Also Viewed Products` to 
see the available options.

Module configuration provides ability to show Also Viewed Products in
one of the following containers:

* Left or Right column

 Use one of these sections, to show the block in right or left column.

* Product additional information

 Use this container, to show block in the main column.

> Please note, that your theme is responsible to output the required container.

Each of the sections has options that allows to configure list mode, 
products count, columns count (in case of grid mode) and image dimensions.

![Configuration](http://magento-alsoviewed.com/images/screenshots/configuration.png)

## Manual
Sometimes you will need to show the block in custom place. Below you'll find some examples.

#### Moving existing block to another container

> This approach is used to move the block to [RWD](RWD-theme-integration) and [Argento tabs](Argento-theme-integration).

1. Enable Also Viewed products block in Product Additional Container.
2. Open `local.xml` file on your theme and add the following code to move the block:

 ```xml
    <catalog_product_view>
        <reference name="product.info.additional">
            <action method="unsetChild"><name>alsoviewed.collateral.wrapper</name></action>
        </reference>
        <reference name="CUSTOM.BLOCK.NAME">
            <action method="append"><name>alsoviewed.collateral.wrapper</name></action>
        </reference>
    </catalog_product_view>
 ```

#### Create new block from layout file
1. Open `local.xml` file on your theme and add the following code:

 ```xml
    <catalog_product_view>
        <reference name="CUSTOM.BLOCK.NAME">
            <block type="core/template" name="alsoviewed.custom.wrapper" before="-">
                <action method="setTemplate">
                    <template>yavva/alsoviewed/wrapper/collateral.phtml</template>
                </action>
                <block type="alsoviewed/products" name="alsoviewed.list" template="yavva/alsoviewed/products.phtml">
                    <action method="setMode"><mode>grid</mode></action>
                    <action method="setProductsCount"><count>4</count></action>
                    <action method="setColumnCount"><count>4</count></action>
                    <action method="setImageWidth"><width>170</width></action>
                    <action method="setImageHeight"><height>170</height></action>
                </block>
            </block>
        </reference>
    </catalog_product_view>
 ```