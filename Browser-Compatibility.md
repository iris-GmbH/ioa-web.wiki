# Supported webbrowser (System Requirements)
This page shows a compatibility table between different webbrowsers for IRMA onAir Web.

##### Application Support
Partially support means that the application can (not as expected) work, but does not have to.
Basic Data retrieval should be possible, but some features are missing or broken. The layout might not be rendered properly.
Those versions are not officially supported by iris-GmbH. Browser with a "Supported - No" tag doesn't work and are needed to be upgraded.

IRMA onAir Web is also functional on mobile devices and tablets. It is necessary to use an
up-to-date mobile browser like Google Chrome or Mozilla Firefox. The build-in browsers
(stock web browser) will most likely not work, due to strongly outdated versions. The build-in
webbrowser version is not defined by the system version. The activation of JavaScript is necessary.

The software is developed in a way that allows the hosting on multiple platforms like Windows, Linux, etc.

#### IRMA onAir Web should be compatible with following browsers
| Browser        				| Constructs as | Zip Filename | Max Zip (Blob) Size | Supported | Notes																				|
| ----------------------------- | ------------- | ------------ | ------------------  | --------- | ------------------------------------------------------------------------------------ |
| Firefox < 13  				| n/a		    | n/a          | n/a           		 | No		 | -		       																		|
| Firefox 13-20  				| data: URI     | No           | n/a           		 | Partially | -		       																		|
| Firefox 20-45    				| Blob          | Yes          | 800 MiB      		 | Partially | Works, with possible minor issues.													|
| Firefox 45+    				| Blob          | Yes          | 800 MiB      		 | Yes       | -		       																		|
| Firefox (Smartphone)			| Blob     		| Yes          | 500 MiB			 | Yes       | Newest version from Store is always supported.										|
| Chrome < 34        			| -      	    | -	           | - 					 | No        | Doesn't work because of a bug in browser implementation.								|
| Chrome 34-49        			| Blob          | Yes          | 500 MiB 			 | Partially | Should work, but no official support.												|
| Chrome 49+        			| Blob          | Yes          | 500 MiB 			 | Yes       | -		       																		|
| Chrome (Smartphone) 			| Blob     		| Yes          | 500 MiB			 | Yes       | Newest version from Store is always supported.										|
| Android Stock Browsers		| ?     		| ?            | ?					 | ?       	 | Engine Version vary. Anything, that has Android 6.0+ should work. 					|
| Internet Explorer < 10        | -           	| n/a		   | n/a          		 | No        | -		       																		|
| Internet Explorer 10        	| Blob          | Yes          | 600 MiB       		 | Partially | -		       																		|
| Internet Explorer 11+         | Blob          | Yes          | 600 MiB       		 | Yes       | -		       																		|
| Edge           				| Blob          | Yes          | ?             		 | Yes       | -		       																		|
| Opera 15+      				| Blob          | Yes          | 500 MiB       		 | Yes       | -		       																		|
| Opera < 15     				| data: URI     | No           | n/a           		 | Partially | -		       																		|
| Safari < 6     				| data: URI     | No           | n/a           		 | Partially | -		       																		|
| Safari 6.1+    				| Blob          | No           | ?             		 | Partially | -		       																		|
| Safari 10.1+   				| Blob          | Yes          | n/a           		 | Yes       | Pre installed on iOS 10, Mac OSX 10.12 (Sierra)										|
