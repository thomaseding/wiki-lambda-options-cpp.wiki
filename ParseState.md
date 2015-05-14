```
namespace lambda_options
{
	template <typename Char = char>
	class ParseState {
	public:
		void operator= (ParseState &&) = delete;
		void operator= (ParseState const &) = delete;

	public:
		ArgsIter<Char> & iter;
		ArgsIter<Char> const end;
	};
}
```

Docs: TODO