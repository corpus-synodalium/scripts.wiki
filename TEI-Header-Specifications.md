Corpus Synodalium adapts the [TEI header guidelines](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/HD.html) and adds in project-specific elements since the source material for the corpus includes manuscripts, facsimiles, and printed transcriptions.

The [sample xml schema files](https://github.com/corpus-synodalium/database/tree/master/documentation/schema/xml_schema_files) provide an example of the header as applied to the CoSyn texts.

**File Description** (`fileDesc`) contains
1. `titleStmt` 
* `title`
* `recordID` 
* `transcription` [indicates if transcription has been completed]
which contains `respStmt`
* `name` [name of transcriber]
* `note` [to indicate date and problems with transcription]
2. `sourceDesc` [details on nature of document and its extant versions including `msDesc` element]
* `baseText`
* `textNeeded`
* `noKnownText`
* `fragment`
* `ocrNote`
* `msDesc`
* `bibl`
* `sourceNote`

**Profile Description** (`profileDesc`) contains details about creation of work [not manifestation]
1. Language
* `langUsage`
* `languageNote`
2. Creation
* `origDate`
* `diocese`
* `province`
* `country`
* `geo` [coordinates]
* `placeNotes`
* `orgName`
* `persName`
* `altName`
* `regnalYears`
* `delegated`
* `classNotes`
3. Text Description (textDesc)
* `domain` [e.g. 'Diocesan']
4. Additional notes (genNotes)

`</teiHeader>




