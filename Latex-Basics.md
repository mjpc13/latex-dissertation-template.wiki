LaTeX is a powerful typesetting system commonly used for creating high-quality documents, especially in academic and scientific domains. This section provides a brief introduction to some essential LaTeX concepts and commands to help you get started.
Document Structure

A LaTeX document generally consists of two main parts: the preamble and the document body. The preamble contains configuration settings, package imports, and document metadata, while the document body contains the actual content of the document.

Here's a basic template for a LaTeX document:

```latex

\documentclass{<document_class>}

% Preamble
% Packages and configuration settings

\begin{document}

% Document body
% Content, sections, figures, tables, etc.

\end{document}

```

## Commands and Environments

LaTeX documents are written using commands and environments. Commands start with a backslash \ and are used to perform specific actions, such as formatting text, including figures, or creating sections. Environments provide a context for a specific type of content, such as lists or tables.

Here are some commonly used commands and environments:

- `\section{<title>}` creates a new section with the given title.
- `\textbf{<text>}` formats the text in bold.
- `\emph{<text>}` emphasizes the text (typically displayed in italics).
- `\cite{<key>}` inserts a citation using a specific reference key.
- `\begin{<environment>}` and `\end{<environment>}` define the beginning and end of an environment, respectively. For example, itemize for bulleted lists or table for tables.

## Images

LaTeX provides robust support for including images in your documents. The graphicx package is commonly used to manage images. Here's an example of how to include an image in your LaTeX document:

```latex

\usepackage{graphicx}

\begin{document}

\begin{figure}
  \centering
  \includegraphics[width=0.8\textwidth]{image_filename}
  \caption{Caption describing the image.}
  \label{fig:example}
\end{figure}

\end{document}
```
In this example, replace image_filename with the actual filename of your image file. The `\includegraphics` command is used to insert the image, and the `\caption` command adds a descriptive caption to the figure. The `\label` command assigns a label to the figure, allowing you to refer to it elsewhere in the document using `\ref{fig:example}`.

## Tables

LaTeX provides comprehensive support for creating tables with various formatting options. The tabular environment is commonly used for table creation. Here's an example of how to create a basic table:

```latex

\begin{table}
  \centering
  \caption{Caption describing the table.}
  \label{tab:example}
  \begin{tabular}{|c|c|}
    \hline
    \textbf{Column 1} & \textbf{Column 2} \\
    \hline
    Item 1 & Value 1 \\
    Item 2 & Value 2 \\
    \hline
  \end{tabular}
\end{table}
```
In this example, the tabular environment is used to define the table structure. The `|` characters create vertical lines, and `c` indicates centered column alignment. The `\caption` command adds a caption to the table, and the `\label` command assigns a label

## Tables with booktabs package
Simple example:

```latex
\begin{table}[htbp]
  \centering
  \caption{Gravimetric analysis of silver halides in a 1.27-mL sample of sea water.}
    \begin{tabular}{lccccc}
        \toprule
          Qty of Sample                & A             & B             & C             & D      & Avg             \\
        \midrule
          Mass (g)                     & 1.399         & 1.32          & 1.328         & 1.408  & 1.364           \\
          Density (g/mL)               & 1.10          & 1.04          & 1.05          & 1.109  & 1.07            \\
          Mass w/ Precipitate (g)      & 13.443        & 13.401        & 13.348        & ---    & 13.397          \\
          Mass AgCl (\num{e-2} g)      & 9.0           & 9.2           & 8.7           & ---    & 8.9             \\
          Moles AgCl (\num{e-4} mol)   & 6.28          & 6.42          & 6.08          & ---    & 6.50            \\
        \bottomrule
    \end{tabular}
  \label{tab:grav1}
\end{table}
```

Check the complete tutorial [here](https://lazyscientist.wordpress.com/2021/07/23/make-better-tables-in-latex-using-booktabs/).

# References and labels

LaTeX allows you to create cross-references within your document using references and labels. References enable you to refer to numbered elements like sections, figures, tables, or equations, while labels assign unique identifiers to these elements.

To create a reference, follow these steps:

1. Assign a label to the element you want to reference using the `\label{<label_name>}` command. For example, `\label{sec:introduction}` assigns a label to a section.
2. To refer to the labeled element, use the \ref{<label_name>} command. For example, \ref{sec:introduction} inserts the section number in the document.

Make sure to compile your LaTeX document multiple times to resolve the references properly.

Labels can be used to refer to various elements, such as sections, figures, tables, equations, or even custom-defined elements. By using references and labels effectively, you can maintain consistency and easily navigate through your document.

## BibTex Entry Types

### Article

An article from a journal, magazine, newspaper, or periodical.

```
@article{CitekeyArticle,
  author   = "P. J. Cohen",
  title    = "The independence of the continuum hypothesis",
  journal  = "Proceedings of the National Academy of Sciences",
  year     = 1963,
  volume   = "50",
  number   = "6",
  pages    = "1143--1148",
}
```

### Book

A book where the publisher is clearly identifiable.

```
@book{CitekeyBook,
  author    = "Leonard Susskind and George Hrabovsky",
  title     = "Classical mechanics: the theoretical minimum",
  publisher = "Penguin Random House",
  address   = "New York, NY",
  year      = 2014
}
```

### Booklet

A printed work that is bound, but does not have a clearly identifiable publisher or supporting institution.

```
@booklet{CitekeyBooklet,
  title        = "Canoe tours in {S}weden",
  author       = "Maria Swetla", 
  howpublished = "Distributed at the Stockholm Tourist Office",
  month        = jul,
  year         = 2015
}
```

### Conference

An article that has been included in conference proceedings. See [inproceedings](https://www.bibtex.com/e/entry-types/#inproceedings) for details.

### Inbook

A section, such as a chapter, or a page range within a book.

```
@inbook{CitekeyInbook,
  author    = "Lisa A. Urry and Michael L. Cain and Steven A. Wasserman and Peter V. Minorsky and Jane B. Reece",
  title     = "Photosynthesis",
  booktitle = "Campbell Biology",
  year      = "2016",
  publisher = "Pearson",
  address   = "New York, NY",
  pages     = "187--221"
}
```

### Incollection

A titled section of a book. Such as a short story within the larger collection of short stories that make up the book.

```
@incollection{CitekeyIncollection,
  author    = "Shapiro, Howard M.",
  editor    = "Hawley, Teresa S. and Hawley, Robert G.",
  title     = "Flow Cytometry: The Glass Is Half Full",
  booktitle = "Flow Cytometry Protocols",
  year      = 2018,
  publisher = "Springer",
  address   = "New York, NY",
  pages     = "1--10"
}
```

### Inproceedings

A paper that has been published in conference proceedings. The usage of conference and inproceedings is the same. The [conference](https://www.bibtex.com/e/entry-types/#conference) entry was included for [Scribe](http://www-sop.inria.fr/members/Manuel.Serrano/scribe/) compatibility.

```
@inproceedings{CitekeyInproceedings,
  author    = "Holleis, Paul and Wagner, Matthias and Koolwaaij, Johan",
  title     = "Studying mobile context-aware social services in the wild",
  booktitle = "Proc. of the 6th Nordic Conf. on Human-Computer Interaction",
  series    = "NordiCHI",
  year      = 2010,
  pages     = "207--216",
  publisher = "ACM",
  address   = "New York, NY"
}
```

### Manual

A technical manual for a machine software such as would come with a purchase to explain operation to the new owner.

```
@manual{CitekeyManual,
  title        = "{R}: A Language and Environment for Statistical Computing",
  author       = "{R Core Team}",
  organization = "R Foundation for Statistical Computing",
  address      = "Vienna, Austria",
  year         = 2018
}
```

### Mastersthesis

A thesis written for the Master’s level degree.

```
@mastersthesis{CitekeyMastersthesis,
  author  = "Jian Tang",
  title   = "Spin structure of the nucleon in the asymptotic limit",
  school  = "Massachusetts Institute of Technology",
  year    = 1996,
  address = "Cambridge, MA",
  month   = sep
}
```

### Misc

Used if none of the other entry types quite match the source. Frequently used to cite web pages, but can be anything from lecture slides to personal notes.

```
@misc{CitekeyMisc,
  title        = "Pluto: The 'Other' Red Planet",
  author       = "{NASA}",
  howpublished = "\url{https://www.nasa.gov/nh/pluto-the-other-red-planet}",
  year         = 2015,
  note         = "Accessed: 2018-12-06"
}
```

### Phdthesis

A thesis written for the PhD level degree.

```
@phdthesis{CitekeyPhdthesis,
  author  = "Rempel, Robert Charles",
  title   = "Relaxation Effects for Coupled Nuclear Spins",
  school  = "Stanford University",
  address = "Stanford, CA",
  year    = 1956,
  month   = jun
}
```

### Proceedings

A conference proceeding.

```
@proceedings{CitekeyProceedings,
  editor    = "Susan Stepney and Sergey Verlan",
  title     = "Proceedings of the 17th International Conference on Computation and Natural Computation, Fontainebleau, France",
  series    = "Lecture Notes in Computer Science",
  volume    = "10867",
  publisher = "Springer",
  address   = "Cham, Switzerland",
  year      = 2018
}
```

### Techreport

An institutionally published report such as a report from a school, a government organization, an organization, or a company. This entry type is also frequently used for white papers and working papers.

```
@techreport{CitekeyTechreport,
  title       = "{W}asatch {S}olar {P}roject Final Report",
  author      = "Bennett, Vicki and Bowman, Kate and Wright, Sarah",
  institution = "Salt Lake City Corporation",
  address     = "Salt Lake City, UT",
  number      = "DOE-SLC-6903-1",
  year        = 2018,
  month       = sep
}
```

### Unpublished

A document that has not been officially published such as a paper draft or manuscript in preparation.

```
@unpublished{CitekeyUnpublished,
  author = "Mohinder Suresh",
  title  = "Evolution: a revised theory",
  year   = 2006
}
```

# Further Learning

LaTeX offers a rich set of features and capabilities. To delve deeper into LaTeX and explore more advanced topics, consider referring to the following resources:

- Online tutorials and guides, such as the LaTeX Wikibook or the LaTeX Project website.
- LaTeX books and publications, which cover various aspects of LaTeX usage and best practices.
- Community forums and discussion boards where you can ask questions and learn from experienced users.

This brief introduction should give you a solid foundation to start working with LaTeX. Experiment, explore, and refer to the extensive LaTeX documentation as you delve further into the world of LaTeX typesetting.