.. (c) 2016 Boundless, http://boundlessgeo.com
   This code is licensed under the GPL 2.0 license.

.. _configuration:

Configuration
=============

Set API key
-----------

To use |current_plugin|, you will need to have an API key, which can be signed up for `here <https://map.what3words.com/register?dev=true>`_.

Once you have an API key, it should be configured in the plugin using the :menuselection:`Plugins --> what3words --> Set API Key` menu item.

.. figure:: img/1-api-key.png
	:align: center
	
	Setting up the API key
	
If you don't configure the API key, you will be prompted to enter one when calling any of the tools the plugin provides.

Use a custom API server
-----------------------

By default, |current_plugin| sends its requests to ``https://api.what3words.com``. To use another API server, open the plugin settings and change these options:

* **API Base URL**: The URL of your API server, without a trailing slash.
* **Do not add /v3 to API URL**: By default, the plugin adds ``/v3`` to the base URL. Enable this option only if your server does not accept ``/v3`` in the URL. It is disabled by default.

For example, with the base URL ``https://geoservices.example.com/w3w``, coordinates are converted with a request to:

* ``https://geoservices.example.com/w3w/v3/convert-to-3wa`` if the option is disabled
* ``https://geoservices.example.com/w3w/convert-to-3wa`` if the option is enabled

The plugin always requires an API key. If your server does not need one, enter any value as the API key.
