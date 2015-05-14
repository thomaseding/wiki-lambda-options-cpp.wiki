```
namespace lambda_options
{
	template <typename Char, typename T>
	bool Parse (ParseState<Char> & parseState, Maybe<T> & out);
}
```

Initializes the `Maybe<T>` `out` parameter to a valid `T` if and only if this function returns `true`.

* See also: [`RawParse<Char, T>`](RawParse)
* See also: [`Maybe<T>`](Maybe)