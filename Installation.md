## Magento Connect
1. Navigate to `System > Magento Connect > Magento Connect Manager`
2. Paste the `http://connect20.magentocommerce.com/community/alsoviewed` 
key and press `Install`
3. Follow `Magento Connect Manager` instructions
4. Disable compilation and clear the cache.

## Modman
1. Navigate to `System > Configuration > Advanced > Developer > Template Settings`
and set the `Allow Symlinks` option value to `Yes`.
2. Now open terminal and run the following commands:

 ```bash
cd /path/to/magento
modman clone git@github.com:vovayatsyuk/magento-alsoviewed.git
 ```

3. Disable compilation and clear the cache.

## Manual
1. Download the [latest release](https://github.com/vovayatsyuk/magento-alsoviewed/releases) from repository.
2. Unpack archive to the Magento root folder.
3. Disable compilation and clear the cache.
