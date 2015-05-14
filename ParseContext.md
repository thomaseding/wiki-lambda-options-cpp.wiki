<pre>namespace lambda_options
{
	template &lt;typename Char&gt;
	class ParseContext&lt;Char&gt; {
	public:
		ParseContext (ParseContext const &amp;) = delete;
		void operator= (ParseContext const &amp;) = delete;

		ParseContext (ParseContext &amp;&amp; other);
		ParseContext &amp; operator= (ParseContext &amp;&amp; other);

		void <a href="#void-parsecontextcharrun-">Run</a> ();

		std::vector&lt;String&gt; const &amp; <a href="#stdvectorstring-const--parsecontextcharargs--const">Args</a> () const;
	};
}</pre>


Objects of the `ParseContext<Char>` class are created by [`Options<Char>::CreateParseContext`](Options#parsecontextchar-optionscharcreateparsecontext-stringiter-begin-stringiter-end-const).


----
* <h6><code>void ParseContext&lt;Char&gt;::Run ()</code></h6>
Runs the parse context against the arguments given by [`Args`](#stdvectorstring-const--parsecontextcharargs--const) with the options added to the `Options<Char>` instance that created this parse context.

  Throws [`ParseFailedException<Char>`](ParseFailedException) if not successful.


----
* <h6><code>std::vector&lt;String&gt; const &amp; ParseContext&lt;Char&gt;::Args () const</code></h6>
Returns the arguments that were used to create this parse context.

  Refer to [`LambdaOptions<Char>::CreateParseContext`](Options#parsecontextchar-optionscharcreateparsecontext-stringiter-begin-stringiter-end-const).