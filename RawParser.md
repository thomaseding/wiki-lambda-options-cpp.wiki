<pre>namespace lambda_options
{
	template &lt;typename Char, typename T&gt;
	struct RawParser {
	public:
		bool <a href="#bool-lambda_optionsrawparserchar-toperator-parsestatechar--parsestate-void--rawmemory">operator()</a> (ParseState&lt;Char&gt; &amp; parseState, void * rawMemory);
	};
}</pre>

* See also: [`Parse<Char, T>`](Parse)


Specialize this class if you want to support parsing of a custom type. If this class is not specialized for your custom type, you will get a compile-time error if the lambda-options code tries to parse it.

This class is already specialized for the following types `T` with `Char = char or wchar_t`:
* `bool`
* `int`
* `unsigned int`
* `float`
* `double`
* `Char`
* `std::basic_string<Char>`
* `std::array<T, N>`
* `lambda_options::ParseState<Char>` (Special: See [`ParseState`](ParseState))


----
* <h6><code>bool lambda_options::RawParser&lt;Char, T&gt;::operator() (ParseState&lt;Char&gt; &amp; parseState, void * rawMemory)</code></h6>
Placement-new constructs an object `T` into `rawMemory` if this function returns `true`. It is then the caller's responsibility to destruct the object. If this function returns `false`, `rawMemory` must not have any alive objects constructed in it at the point of return.
  * See also: [`ParseState`](ParseState).