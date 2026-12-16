# Trace a setting from Preferences to eChart

[Home](Home) / [All topics](Contents) / [Developers](Developer-guide)

A guide says to look under **Display & UI**. A user says the switch lives under **eChart**. How can you tell whether to change the guide or the code?

Use the [two-provider exercise](Demo-document-folders) on a test installation and keep the checked-out revision alongside it. The examples below use [6835fa59bad](https://github.com/carlos-emr/carlos/commit/6835fa59bad1d0febd437c206fd0ea4045b0a69a), the reviewed beta 11 candidate.

## Start with the words the user sees

Open **Preferences → eChart**. The English label on this build reads **File Documents in Folders by Document Type**. The choices are **Yes** and **No**.

![English folder label in the running provider preferences](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-document-folders-grp02.png)

From the CARLOS repository root, look up the label and the panel.

```bash
git rev-parse --short HEAD
git grep -n 'echart_show_group_document_by_type' -- src/main/resources/oscarResources_en.properties
git grep -n -e 'secEchart' -e 'GROUP_DOCUMENTS_BY_TYPE' -- src/main/webapp/WEB-INF/jsp/provider/providerpreference.jsp
```

![English resource string and eChart accordion target in the preferences JSP](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-developer-document-folders-devlabel.png)

The [preferences JSP](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/src/main/webapp/WEB-INF/jsp/provider/providerpreference.jsp) places the radio group in `secEchart`. The [grouping note](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/docs/echart-document-grouping.md) explains the two layouts. Its panel and option names differ from this build. The user guide uses the visible labels.

## Follow the stored choice

```bash
git grep -n 'GROUP_DOCUMENTS_BY_TYPE' -- src/main/java
```

![The enum property name, default false and its typed accessor](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-developer-document-folders-devenum.png)

[The enum](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/src/main/java/io/github/carlos_emr/carlos/encounter/display/EchartDisplayPreference.java) associates the property with a default of `false`. In [EctDisplayDocs2Action](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/src/main/java/io/github/carlos_emr/carlos/encounter/pageUtil/EctDisplayDocs2Action.java), check whose provider number goes into the lookup, how the value is read and where a document receives its folder name.

![Logged-in provider lookup, the trimmed true comparison and the folder assignment](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-developer-document-folders-devread.png)

It reads the logged-in provider’s preference. The action sorts the list by date and, when grouping is enabled, sets the folder using the document type. A missing type has a fallback label. The [display preferences reference](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/docs/echart-display-preferences.md) covers the related controls.

## Test the observable difference

Use two named providers with access to one fictional chart and one identified file. Record the original preferences before starting.

| Check | Expected observation |
| --- | --- |
| A selects Yes, saves and reopens Preferences | Yes persists |
| A reloads eChart | Type folders and counts appear |
| A opens a folder and its receipt | The expected document opens |
| B still has No and reloads the same chart | The two titles appear in a flat list |
| B opens the receipt | The document number agrees with A’s |
| A restores No and reloads | The flat list returns |

![The receipt beneath its expanded eForm folder for provider A](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-document-folders-grp06open.png)

![The same file listed directly for the other provider](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-document-folders-grp08.png)

In the test both links resolved to **4974**. Record the identity from your own fixture. Production record numbers have no place in a public issue or test file.

[Architecture and codebase](Architecture-and-codebase) · [Where did my documents go when I turned on folders?](Demo-document-folders) · [Testing and quality](Testing-and-quality)
