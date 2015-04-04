legend:

by "one shot section" i mean:
"##[One Shots](/r/hfy/wiki/authors/author-name/one-shots)"

by "series section" i mean:
"##[Series](/r/hfy/wiki/series/series-name)"


by "series header" i mean "series name" proceeded by any number of '#' and then a link to a /r/hfy/wiki/series/series_name
ie: ####[Series Name](/r/hfy/wiki/series/series_name)

by "author section" i mean "series name - by authors name" or "one shots - by authors name" proceeded by any number of '#' and then a link to /r/hfy/authors/authors_name
ie: ##Series name - created by:[authors-name](/r/hfy/wiki/authors/author-name)


(in all of these cases only link matter not the names - the part in square brackets)


now:


#adding one shot

bot will read 100 of new submissions every 30 seconds for every one:

* if authors page does not exist
** create it append one shot section
** append a story link beneath one shot section

* if authors page does exist but does not have one shots section
** if there exist any series header
*** append one shot section over the first series header
*** append story link beneath one shot section

* if authors page does exist and do have one shot section
** append story link beneath the last link in one shot section

* if the page /r/hfy/wiki/authors/one-shots does not exists
** create it and append author section
** append story link under author section

* if the page /r/hfy/wiki/authors/one-shots does exist but do not have authors section
** create authors section
** append story link under it

* if the page /r/hfy/wiki/authors/one-shots does exist and do have authors section
** append story link under the last link beneath authors section

(if the link already exists under the correct section it will not be added again)


#updating series section(PM "series: series name"):

* if any series header exists on authors page:

** if none of them link to the series bot is told to add to then add the new series header above the first existing series header with the same number of '#' as the already existing series headers

** if one of the series headers links to the series we want we just append to the end of the list

* if no series headers exists on authors page:

** append series section to the bottom of the page
** append series header underneath series section
** append story link underneath series header
