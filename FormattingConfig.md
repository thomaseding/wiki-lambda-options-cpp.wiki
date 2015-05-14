<pre>namespace lambda_options
{
	template &lt;typename Char&gt;
	class FormattingConfig {
	public:
		<a href="#formattingconfigcharformattingconfig-">FormattingConfig</a> ();

	public:
		size_t <a href="#size_t-formattingconfigcharmaxwidth">maxWidth</a>;
		std::vector&lt;String&gt; <a href="#stdvectorstring-formattingconfigcharhelpgroupfilter">helpGroupFilter</a>;
	};
}</pre>


* See also: [`Options<Char>::HelpDescription`](Options#string-optionscharhelpdescription-formattingconfig-const--config-const)

----
* <h6><code>FormattingConfig&lt;Char&gt;::FormattingConfig ()</code></h6>
Creates a `FormattingConfig` object with:
  * `maxWidth = 80`
  * An empty `groupFilter`


----
* <h6><code>size_t FormattingConfig&lt;Char&gt;::maxWidth</code></h6>
Determines the maximum width of the output given by [`LambdaOptions<Char>::HelpDescription`](LambdaOptions#string-lambdaoptionscharhelpdescription-formattingconfig-const--config-const). This width may not be honored if too small.


----
* <h6><code>std::vector&lt;String&gt; FormattingConfig&lt;Char&gt;::helpGroupFilter</code></h6>
If non-empty, [`LambdaOptions<Char>::HelpDescription`](LambdaOptions#string-lambdaoptionscharhelpdescription-formattingconfig-const--config-const) will only display [`Keyword`](Keyword)s if their `helpGroup` member is contained in `helpGroupFilter`.