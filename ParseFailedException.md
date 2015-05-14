```
namespace lambda_options
{
	template <typename Char>
	class ParseFailedException : public Exception {
	public:
		typedef std::basic_string<Char> String;

		ParseFailedException (size_t beginIndex, size_t endIndex, std::vector<String> const & args);

		virtual char const * what () const throw() override;

	public:
		String message;
		size_t beginIndex;
		size_t endIndex;
	};
}
```

* See also: [`Exception`](Exception).