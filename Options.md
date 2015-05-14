<pre>namespace lambda_options
{
	template &lt;typename Char = char&gt;
	class Options {
	public:
		<a href="#optionscharoptions-">Options</a> ();
		<a href="#optionscharoptions-optionsconfig-const--config">Options</a> (OptionsConfig const &amp; config);

		template &lt;typename Func&gt;
		void <a href="#void-optionscharaddoption-string-const--keyword-func-const--func">AddOption</a> (String const &amp; keyword, Func const &amp; func);

		template &lt;typename Func&gt;
		void <a href="#void-optionscharaddoption-keywordchar-const--keyword-func-const--func">AddOption</a> (Keyword&lt;Char&gt; const &amp; keyword, Func const &amp; func);

		template &lt;typename StringIter&gt;
		ParseContext&lt;Char&gt; <a href="#parsecontextchar-optionscharcreateparsecontext-stringiter-begin-stringiter-end-const">CreateParseContext</a> (StringIter begin, StringIter end) const;

		String <a href="#string-optionscharhelpdescription--const">HelpDescription</a> () const;

		String <a href="#string-optionscharhelpdescription-formattingconfig-const--config-const">HelpDescription</a> (FormattingConfig const &amp; config) const;

		void <a href="#void-optionscharsetgrouppriority-string-const--group-int-priority">SetGroupPriority</a> (String const &amp; group, int priority);
	};
}</pre>


----
* <h6><code>Options&lt;Char&gt;::Options ()</code></h6>
Equivalent to calling `Options(OptionsConfig())`.


----
* <h6><code>Options&lt;Char&gt;::Options (OptionsConfig const &amp; config)</code></h6>
Creates an empty `Options` object with the supplied configuration.
  * See also: [OptionsConfig](OptionsConfig)

----
* <h6><code>void Options&lt;Char&gt;::AddOption (String const &amp; keyword, Func const &amp; func)</code></h6>
Equivalent to calling `AddOption(Keyword(keyword), func)`.


----
* <h6><code>void Options&lt;Char&gt;::AddOption (Keyword&lt;Char&gt; const &amp; keyword, Func const &amp; func)</code></h6>
Adds an option to the `Options` object. When option parsing is performed, the added option will be matched if `keyword`'s name is matched and the following command-line arguments can be successfully parsed to the arguments `func` accepts. If the option is matched, `func` will be called with the parsed arguments.

  In the case where multiple added options can be matched, only one will be called. The precedence rules are the following. (Ties are broken by going down this list.)
    1. Named `Keyword`s have priority over those without names.
    2. Higher function arities have priority.
    3. Options added before others have priority.

  * `func` must return `void` and is allowed to throw exceptions.

  * Throws [`OptionException`](OptionException) when the option to be added conflicts with an existing option. Options are defined to conflict if their keyword names overlap and their function arities are the same.

  * See also: [`Keyword<Char>`](Keyword)

----
* <h6><code>ParseContext&lt;Char&gt; Options&lt;Char&gt;::CreateParseContext (StringIter begin, StringIter end) const</code></h6>
Creates a new [`ParseContext<Char>`](ParseContext) for parsing the arguments given by the range `[begin, end)`.


----
* <h6><code>String Options&lt;Char&gt;::HelpDescription () const</code></h6>
Equivalent to calling `HelpDescription(FormattingConfig())`.


----
* <h6><code>String Options&lt;Char&gt;::HelpDescription (FormattingConfig const &amp; config) const</code></h6>
Returns a formatted help description given by the options added to this object and `FormattingConfig`.

  Refer to [`Keyword<Char>`](Keyword) for the members that describe an option.

  Refer to [`FormattingConfig`](FormattingConfig) to control how the description is formatted.


----
* <h6><code>void Options&lt;Char&gt;::SetGroupPriority (String const &amp; helpGroup, int priority)</code></h6>
When determining the order that `Keyword`s are displayed through `HelpDescription`, they are grouped by their according `helpGroup` member's priority. Lower priority values are displayed before higher priority values. If a group has no priority, it is defaulted to `0`.