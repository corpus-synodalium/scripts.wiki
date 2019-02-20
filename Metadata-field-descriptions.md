**Metadata Field Descriptions – Main Database**
Rowan Dorin

These fields are mapped onto TEI header elements. See the [TEI header specifications page](https://github.com/corpus-synodalium/database/wiki/TEI-Header-Specifications) for details.

NB: Fields that are underlined will be found in all records; other fields may be blank

**IDENTIFIER**
RecordID: unique identifier, starting at 0001; expressed in four-digit form in filenames, but not in database

**DATING**
Date: dates are expressed numerically; where a date is uncertain, an arbitrary intermediate year is given and the Year Code is followed by a “c”
Year
Month
Day
Circa [=ca.]: field is marked ‘Yes’ if the issuing year is uncertain; it is not checked if the uncertainty concerns only the month/day
Dating Notes: discursive field giving date ranges (for texts of uncertain dating) or other remarks concerning the dates of the text

**PLACE**
Place: the place where the council or synod associated with the text’s issuing occurred (which is usually, though not always, the diocesan or metropolitan see)
Place
Diocese (often omitted in the case of provincial or legatine councils)
Province (often omitted where a diocese is directly subject to the Holy See)
Most records include entries for both diocese and province; some lack one or the other; no records lack both.
Country_Modern (the country in which the place of issue is currently located)
Latitude (for the place of issue; usually taken from GeoHack)
Longitude (for the place of issue usually taken from GeoHack)
WikiData (The Wikidata record ID corresponding to the place; at present this field is blank)
PlaceNotes: discursive field giving further information concerning place, diocese, or province

**TYPE**
Classification: The nature and jurisdictional scope of the text 
Classification (options include):
Diocesan: legislation issued at or in association with a diocesan synod)
Provincial: legislation issued at or in association with a provincial council (or a council bringing together several neighboring provinces)
Legatine: legislation issued at or in association with a legatine or national council
Liber Synodalis: normally, a systematic collection of diocesan legislation, often similar to (or even indistinguishable from) a diocesan compilation
Compilation (Diocesan): a gathering of earlier diocesan legislation, sometimes with emendations or additions
Compilation (Provincial): a gathering of earlier provincial legislation, sometimes with emendations or additions
Abstract/Abbreviation: a summary or abbreviated version of an existing text
Other: these include texts such as episcopal mandates or synodal ordines that do not fit neatly into the above categories but have nevertheless been included in the corpus for some reason
Unclear
Issuing Authority: The ecclesiastical authority in whose name the legislation is principally promulgated; in the case of provincial councils, the name of the metropolitan is given
Issuing Authority: the name of the issuing bishop/archbishop/prelate 
Issuing Authority Alt: common alternative spellings of the name of the issuing authority
Regnal Years: the years in which the issuing authority served as bishop/archbishop of the jurisdiction concerned
Start (Year)
End (Year)
Delegated: checked ‘Yes’ if the competent ecclesiastical authority delegated the task of promulgating the statutes to an official (usually a vicar general, though in cases of sede vacante this might be a neighbouring bishop or apostolic administrator)
Classification Notes: discursive field giving information on the classification decision; in cases where the issuing of the text was delegated to someone other than the bishop/archbishop, their name and office is usually given here

**TEXT** 
Text Needed: marked yes if I have not yet managed to consult a manuscript/edition of the text or acquire a copy thereof
No Known Text: marked yes if no known copies of the text are known to survive (or remain unidentified)
Fragment: marked yes if a text is significantly incomplete (i.e. not just marred by occasional lacunae)
Language: the principal language in which the text is written
Language (options include):
Latin
Italian
Middle Dutch
Middle English
Middle High German
Occitan
Old Catalan
Old French
Old Norse
Old Polish
Old Portuguese
Old Spanish
Language Notes: these indicate if other languages are substantially present in the text
Source: the manuscript or printed editions from which the text is taken
Source: a manuscript witness for a given text. This is usually left blank, where a printed edition is available; where it is listed, it is not necessarily the best manuscript witness – rather it is the best manuscript witness that has so far been consulted.
Source_Other: one or more additional manuscript witnesses (or occasionally early modern transcriptions of the manuscript listed under “Source”); the list is rarely comprehensive
Edition: the printed edition (where such exists) from which the transcription was derived
Edition_Other: one or more additional printed editions; the list is rarely comprehensive
Source Notes: discursive field giving information on manuscript sources or printed editions, including URL for digital copies or library shelfmarks for hard-to-find editions

**TRANSCRIPTION**
Transcription Notes: discursive field giving information concerning transcription difficulties or outstanding issues
Base Text: The source from which the transcription was created, or against which transcription can be checked (note that multiple boxes can be checked yes)
Hard Copy Scan: either a library hard copy or a personal copy was scanned to create a PDF
WebDownload: an online PDF/image was downloaded (e.g. from Google Books)
Data Capture: the text was manually inputted by a member of the project team or a transcription service (usually based on a hard copy scan or a web download)
Digital MS: I possess a digital scan of the manuscript source, or of a microfilm image thereof
Microfilm: I possess a microfilm of the manuscript source
Other: the transcription was derived from some other text format, or (in the case of manuscripts/rare printed editions) was copied directly onsite without a digital copy being made
OCR: marked yes if OCR technology was used to produce an initial transcription (note this field was added late, and many transcriptions that were initially generated from OCR technology are therefore not marked accordingly); in general, ABBYY FineReader was the preferred OCR tool
Transcription (only one can be checked yes)
Not Started: Transcription has not yet begun
In Process: Text is in queue for transcription
Completed: Transcription has been created and corrected, but not reviewed by RWD
Reviewed: Transcription has been reviewed by RWD (though that certainly does not mean that it is error-free!)
Add here: ##5-9 of the Notes.txt fields below

**CONTEXT**
General Notes: discursive field for miscellaneous information about the text
Biblio Refs: Important Bibliographical References (note that this field is usually empty, but will hopefully be expanded over time as a digital bibliography is created)


Metadata Field Descriptions – _Notes.txt Files
NB: the first four fields can all be completely ignored and need not be carried over into the XML-markup version of the text; they serve only to facilitate the transcription clean-up process

Record ID: four digit numerical unique identifier, which should match the first four digits of the file name and the corresponding database entry
Date: The year text was issued (arbitrary, where dating is uncertain - in which case date range is usually given here as well, in parentheses)
Location: Generally equivalent to ‘Place’ field in database
Source: Indicate the principal MS and/or printed edition from which transcription was derived
--
Transcribed by: the name of the project member responsible for transcribing from the MS or printed edition, for correcting the initial OCR-generated transcription, and/or for formatting the transcription according to the project guidelines
Date Started: the date the project member began transcribing/correcting/formatting the text
Date Finished: the date the project member finished transcribing/correcting/formatting the text
Reviewed RWD: this field is added once the transcription has been reviewed by RWD, and gives the date at which the review took place
Problems or Queries: introduces a list of any issues or concerns arising from the transcription, as well as any important editorial decisions that affected the correction process
--
Notes: any editorial notes or concerns will be noted here, with numbers in square brackets corresponding to numbered-and-square-bracketed entries in the corresponding text (not all texts will have notes, but some will have dozens or more)
