# Export to other common formats
([sergiopasra](https://github.com/sergiopasra))

The user should be able to export the data format to other formats commonly used in Astronomy (e.g FITS). This will allow the user to continue working with legacy tools that do not support the data format

_Comments_

* I think this could also be expanded to mean the converse: that we have to hold at least the information that is contained in FITS file in the new data format. This is also critical for migration. Or perhaps this a separate use case?  =([brian](https://github.com/brianthomas))

* I (@timj) don't think this is a use case at all. The above is expressed as a requirement. There are two approaches here: migrate common astronomy tools to support the format natively and, secondly, provide an application (much like Starlink CONVERT) to allow import and export from/to FITS. As @brianthomas says, the requirement on the format itself is that all data currently contained in a FITS file can be represented in the new format (the converse does not have to be true although it does lead to pain and suffering for the people that haven't migrated to the new format yet). Everything else is an implementation detail.

* @timj sounds like you object on 2 counts: wording of the description and the need for this. Based on the ground rules, its not fair to discount the need; you may decide (along with others) to vote down related requirements later. I do think we might ask for more clarification; perhaps the author meant the converse case or has other details which might make this less controversial. Either way, I'll make a note to include the converse case should it not be covered here.  =([brian](https://github.com/brianthomas))

* Ok, but use cases have to be written as use cases. Requirements derive from use cases. Anything of the form "XXX should/shall happen" is a requirement. I wasn't objecting to the requirement that we provide format conversion facilities. The use case is something along the lines of Astronomer X wants to use common tools such as DS9 to display the data and IDL to analyze it. (@timj)

* PS I (@timj) am starting to wonder if discussions on use cases should be in Github Issues referencing the particular Use Case. That would make things much easier to track and include notifications.

* Yes, I have to agree, notifications are important. I've been trolling this issue "manually" and I can tell already this won't 'scale'. Lets talk about it. (@brianthomas)