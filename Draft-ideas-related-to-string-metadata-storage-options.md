These notes look at scenarios for managing information about base direction for plain text strings.

## Where strings come from, and what comes with them

Strings may originate in various ways and in various contexts. Those contexts may or may not carry information about language and base direction.  

Whether or not language and base direction information can be obtained from the context or supplied explicitly depends on the process used to produce the string.

Basically, the following five outcomes are possible when it comes to representing strings using RDF or JSON-LD.

1. **language and base direction are both known**
   - this may be the case where a user types the string into an HTML form field and the producer computes the language and direction from the DOM
   - it could also happen if the data source contained fields or datatypes that indicate both language and direction
2. **neither language nor base direction are known**
   - this is likely if the strings are extracted from an existing JSON file containing plain text strings or from a CSV file
   - this would also be the case if strings are extracted from a data format that allowed for language to be associated with strings, but the content developer didn't use that feature
3. **language is known, but base direction is not**
   - this may be the case for strings extracted from a JSON-LD database where language information has been provided
   - it is not likely to be the case for HTML forms, since it will usually be possible to detect the base language by obtaining computed values from the DOM, or by first-strong heuristics
4. **language is unknown, but base direction is known**
   - this could be the case where, say, a Web Publishing manifest is created by hand without language information but where the user adds RLM/LRM at the start of the string so that first-strong heuristics can be used 
5. **language is incorrect, but base direction is known**
   - this could arise where a user types, say, Hebrew into a form on an English page. It should be possible to identify the direction of the text, but the language information in the DOM (English) will be incorrect.



## Worked examples for storing metadata

These worked examples test how various approaches to storing metadata would manage to produce the correct base direction for each of the above scenarios.

### Relying on BCP47 language tags to ascertain base direction

In this scenario, only the language of the string is stored. The consumer ascertains the base direction for a string by looking at the BCP47 language tag for that string (which may be set for the whole resource, and overridden for specific strings) and associating the language with a script, and then associating a script with a base direction.

BCP47 language tags are usually as short as possible. For example, Hebrew should normally be just `he`, and not `he-Hebr`.  In fact, BCP47 has a script suppression rule for Hebrew.  

If a language can be written in more than one script, however, the script tag should be added, so that the directional information is clear, eg. Azeri can be written in Latin, Cyrillic, and Arabic scripts, and in the latter case `az-Arab` should be used to clearly indicate the necessary base direction. Script subtags should also be used for unusual circumstances where the script used for text in a particular language is not that usually used, eg. `he-Latn`.  

Note that the script subtag is not always the last, or the second, item in a language tag, however the subtag length constraints in BCP47 (4 characters for script subtags) can help in locating it.  However, a list that derives direction from language tags may need to consider multiple subtags in some cases, such as az-IQ (Azeri used in Iraq).

1. both language and base direction are known.  
   - store the  language information and rely on that to carry information about the direction to the consumer
   - eg.  ```"mystring"@ar``` 
   - if a language can be written in more than one script, extend the BCP47 language tag, eg.
   - ```"mystring"@az-Arab```

2. neither language nor base direction is known.
   - no information is stored, eg. ```"mystring"```
   - where there is no language information, first-strong heuristics should be applied by the consumer to guess at the base direction

3. language is known, but base direction is not.
   - store the language information, and from that infer the base direction, as per 1, ie.
   - ```"mystring"@ar```
   - consumers should do the inference rather than first-strong heuristics because it is more likely to be correct

4. language is NOT known, but base direction is known.
   - here we hit a problem, since BCP47 has no way to represent direction alone, and fudging by using an arbitrary script subtag such as ```"mystring"@und-Arab"``` is misrepresenting the data (it might be Hebrew, or Thaana, etc)
   - presumably the best we can do, other than add the language information retrospectively, is omit the information and ask the consumer to apply first-strong heuristics to guess at the base direction
   - note that here we lose valuable information that actually exists, because we don't have a separate way to store direction.

5. language is incorrect, but base direction is known
   - here is another problem: imagine, for example, that a user types a Hebrew string into a form field on an English page.  It is still possible to derive the necessary base direction for the string (by running first-strong heuristics against the input text, or by users manually setting the direction of the form field), however the language information (derived from that of the surrounding English form) will be incorrect.  If the language tag is the only thing that is stored, the consumer will get the wrong message about base direction, and all these strings will be incorrectly rendered.
   - what’s important to note is that if it were possible to store the base direction separately from the language, then this problem would not arise (although operations related to language, such as font application, would of course still be problematic).

Consumers receiving strings that have been stored in this way must be required to extract direction information by looking up the script used by a language (which will typically not be expressed explicitly), and then deriving a direction consistent with that script. If the data format used to store the strings doesn't place that requirement on consumers, then it is likely that many consumers will not do it.

A possibly significant problem with this approach is that the list of languages that represent text written in RTL scripts is not easy to define, and is potentially quite long.  In addition, consumers will need to regularly update their behaviour as and when new languages are added to BCP47.