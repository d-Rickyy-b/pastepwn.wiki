This page should give a short overview over all available analyzers.

| Name | Description |
|------|-------------|
|[AlwaysTrueAnalyzer](https://github.com/d-Rickyy-b/pastepwn/blob/master/pastepwn/analyzers/alwaystrueanalyzer.py)|This analyzer matches every paste because it always returns True. Perfect for storing all pastes in a database|
|[BasicAnalyzer](https://github.com/d-Rickyy-b/pastepwn/blob/master/pastepwn/analyzers/basicanalyzer.py)|The base class for all other analyzers to derive from|
|[BcryptHashAnalyzer](https://github.com/d-Rickyy-b/pastepwn/blob/master/pastepwn/analyzers/bcrypthashanalyzer.py)|Matches any bcrypt hash|
|[CreditCardAnalyzer](https://github.com/d-Rickyy-b/pastepwn/blob/master/pastepwn/analyzers/creditcardanalyzer.py)|Finds any credit card number|
|[DatabaseDumpAnalyzer](https://github.com/d-Rickyy-b/pastepwn/blob/master/pastepwn/analyzers/databasedumpanalyzer.py)|Finds certain database dumps such as the ones described in [Troy Hunt's blog post](https://haveibeenpwned.com/Pastes)|
|[DBConnAnalyzer](https://github.com/d-Rickyy-b/pastepwn/blob/master/pastepwn/analyzers/dbconnstringanalyzer.py)|Finds any database connection string such as `mongodb://example.com:8000`|
|[GenericAnalyzer](https://github.com/d-Rickyy-b/pastepwn/blob/master/pastepwn/analyzers/genericanalyzer.py)|Takes any arbitrary function pointer and executes that function to analyze new pastes|
|[IBANAnalyzer](https://github.com/d-Rickyy-b/pastepwn/blob/master/pastepwn/analyzers/ibananalyzer.py)|Matches any IBAN - It even got a special method to check if the found IBAN is valid|
|[MailAnalyzer](https://github.com/d-Rickyy-b/pastepwn/blob/master/pastepwn/analyzers/mailanalyzer.py)|Matches any email address matching a certain email regex defined in the analyzer|
|[MD5HashAnalyzer](https://github.com/d-Rickyy-b/pastepwn/blob/master/pastepwn/analyzers/md5hashanalyzer.py)|Finds any md5 hash|
|[PastebinURLAnalyzer](https://github.com/d-Rickyy-b/pastepwn/blob/master/pastepwn/analyzers/pastebinurlanalyzer.py)|Finds references to other pastebin URLs - since it's derived from the URLAnalyzer it got a special method to resolve the URL|
|[PhoneNumberAnalyzer](https://github.com/d-Rickyy-b/pastepwn/blob/master/pastepwn/analyzers/phonenumberanalyzer.py)|Finds phone numbers in the international format via regex|
|[PrivateKeyAnalyzer](https://github.com/d-Rickyy-b/pastepwn/blob/master/pastepwn/analyzers/privatekeyanalyzer.py)|Finds multiple kinds of private key files posted to pastebin|
|[RegexAnalyzer](https://github.com/d-Rickyy-b/pastepwn/blob/master/pastepwn/analyzers/regexanalyzer.py)|Base class for all analyzers using regex to match pastes|
|[SHAHashAnalyzer](https://github.com/d-Rickyy-b/pastepwn/blob/master/pastepwn/analyzers/shahashanalyzer.py)|Matches all kinds of SHA hashes|
|[URLAnalyzer](https://github.com/d-Rickyy-b/pastepwn/blob/master/pastepwn/analyzers/urlanalyzer.py)|Matches any kind of URL - got a special method to resolve URLs and hence check their validity|
|[WordAnalyzer](https://github.com/d-Rickyy-b/pastepwn/blob/master/pastepwn/analyzers/wordanalyzer.py)|Matches words via the Python built-in `in` (such as `if 'myword' in string`)|