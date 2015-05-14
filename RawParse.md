```
namespace lambda_options
{
	template <typename Char, typename T>
	bool RawParse (ParseState<Char> & parseState, void * rawMemory);
}
```

Equivalent to calling `RawParser()(parseState, rawMemory)`.

You usually would not want to call this function directly. Normally you would use `lambda_options::Parse` Instead.

* See also: [`RawParser<Char, T>`](RawParser)
* See also: [`Parse<Char, T>`](Parse)