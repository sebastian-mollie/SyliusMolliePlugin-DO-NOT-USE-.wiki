With the beta release, we are adding some important frontend changes.

1. Adding an onboarding wizard tour.
2. Removing gulp from the plugin.
3. Webpack configuration for the entire plugin.

ad.1 Onboarding wizard is a kind of step-by-step tutorial showing the operation and configuration of the plugin in the admin panel, intended mainly for new users, while also current users are able to start the tutorial at any time.

ad.2 In the plugin there is a stratification involving the simultaneous use of the gulp and the webpack, the use of both tools to build assets at once is not needed, it caused more problems and required the use of more commands, we decided to completely remove the gulp and switch to the webpack.

ad.3 The webpack changes are one of the biggest changes in this release. We've added two webpack configurations, one in root for projects that install mollie as a plugin, and a separate config in directory tests/application for people looking to run mollie in a test environment. There are several options for modifying and configuring the webpack depending on its use - which we will discuss below.

case: connecting mollie plugin into your project

3.1.1 If you use webpack in your own project, you can import mollie webpack config and add it to your own (root) webpack config and also add this to your export module
example: 
`In your root webpack config add:`
`const molliePluginConfig = require('../../webpack.config');`
`module.exports = [shopConfig, adminConfig, molliePluginConfig];`

The mollie assets will be build in directory specified in mollie webpack config but you can change this as you want, the base one is:
`.setOutputPath('public/bitbag')`
`.setPublicPath('/bitbag')`

3.1.2 If you are using the webpack in your own project, you can add entries to your own (root) webpack configuration which will build the mollie resources in the directory of your choice, the pre builded mollie assets are located in: 
`../MolliePluginRootDirectory/src/Resources/assets/admin/entry.js  //scss and js files are imported into entry.js file`
`../MolliePluginRootDirectory/src/Resources/assets/shop/entry.js  //scss and js files are imported into entry.js file`

3.2 If you are not using webpack, mollie plugin provide builded assets you can import into your own project, the builded assets are located in:
`../MolliePluginRootDirectory/src/Resources/public/bitbag/mollie/admin.css `
`../MolliePluginRootDirectory/src/Resources/public/bitbag/mollie/admin.js `
`../MolliePluginRootDirectory/src/Resources/public/bitbag/mollie/shop.css `
`../MolliePluginRootDirectory/src/Resources/public/bitbag/mollie/shop.js `

case: runing mollie plugin in test enviroment

3.3 For testing purpose you have another webpack config in your tests/application, it will build your mollie and sylius assets in `tests/application/public/build/mollie-admin`
`tests/application/public/build/mollie-shop`


