```
namespace lambda_options
{
	class Exception : public std::exception {
	public:
		Exception (std::string const & message);

		virtual char const * what () const throw() override;
	};
}
```

The base exception class used by all thrown objects in the [lambda-options](..) toolkit.