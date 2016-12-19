# Initial findings

https://travis-ci.org/GnarledHarpy06/Aurora/jobs/185051472

Status: Red

## File types

Which file extensions did you enable linting, and which bears were used?

| Ext.  | Bears used
| ----- | -----------
| .cs	| CSharpLintBear, SpaceConsistencyBear, CPDBear
| .cpp	| CPPCleanBear, CPPCheckBear, CPDBear, GNUIndentBear, ClangComplexityBear
| .c	| CSecurityBear, GNUIndentBear, ClangComplexityBear
| .json	| LineLengthBear, SpaceConsistencyBear, KeywordBear, JSONFormatBear
| .yml	| LineLengthBear, SpaceConsistencyBear, KeywordBear, YAMLLintBear
| .md	| KeywordBear, LineLengthBear, SpaceConsistencyBear, MarkdownBear
| .py	| PycodestyleBear
| .xml	| XMLBear, LineLengthBear, SpaceConsistencyBear, KeywordBear
| All	| InvalidLinkBear, coalaBear, FilenameBear
	
Which file types are not supported? none

Which file types had errors? Every file types as mentioned above

## Errors

<paste the sections of the build log which shows the types of linting errors>