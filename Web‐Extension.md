The Web-Extension module is hard coded to block youtube.com by partial and full domain name as well as through keyword searches. It will redirect to google.com currently once youtube's domain name is searched and once it is, google.com will appear in place of the youtube.com search. Currently the block list is set through a defined list in the code base which can be expanded upon or reduced to nothing if desired. 

manifest.json:
--Contains--
The basic permissions needed for the web extension along with versions of the manifest and extension. 
Also lists the main javascript file to be called which is script.js in this case and the rule set to be used for matching the criteria of the block list and domain searches. 

script.js:
--Contains--
The 3 functions used to filter searches by partial and full domain names as well as keyword searches. The 3 functions are called with the searches filtering the youtube.com domain search and redirecting to google.com when a match happens.  