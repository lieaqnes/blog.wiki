we have some issues about setRequestHeader options.headers in our project.

Our framework is based on backbonejs. we use save and fetch in backbonejs. The two functions will use Backbone.sync to call Backbone.$.ajax. So all the calls depend on jquery.ajax.
`Backbone.ajax(_.extend(params, options))`

So I deep into Jquery.ajax.

first of all, all the options passed to ajax function will set first.
`s = jQuery.ajaxSetup( {}, options ),`

Then we call this function `inspectPrefiltersOrTransports( prefilters, s, options, jqXHR );`. Before implement it, we should know what is prefilters. prefilters is some function which we use `ajaxPrefilter: addToPrefiltersOrTransports( prefilters ),` to define. addToPrefiltersOrTransports function is used to add prefilters and transports. For example, if we use `jquery.ajaxPrefilter(function(options, originalOptions, jqXHR) {})` this function will be push to the array prefilters. Then we entered the code `inspectPrefiltersOrTransports( prefilters, s, options, jqXHR );`, we will run the function FIFO. It means if we have define two functions, the app will run the first function and then the second. So if the first function has some logic about options.headers, and the second one also have some logic about options.headers, the second on have higher priority. They can also change options which is defined in ajax call. In a word, options.header will be changed in Jquery.ajaxPrefilter function.

The next code is about headers.
`for ( i in s.headers ) {
			jqXHR.setRequestHeader( i, s.headers[ i ] );
		}` This function will put all the headers to a variable called setRequestHeader.`setRequestHeader: function( name, value ) {
					var lname = name.toLowerCase();
					if ( !state ) {
						name = requestHeadersNames[ lname ] = requestHeadersNames[ lname ] || name;
						requestHeaders[ name ] = value;
					}
					return this;
				},`After that all the variable in options.headers have been stored in requestHeaders.

The last function is beforeSend`Function( jqXHR jqXHR, PlainObject settings )`. if we use this code`xhr.setRequestHeader('test', 'aaa');`, the headers will replace something in requestHeaders. 


Lastly, we use requestHeaders to call api.


