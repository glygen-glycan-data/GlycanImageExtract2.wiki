## Extractor Results
Once the extractor analysis is complete, the glycan extraction results are rendered. A manuscript citation, if available, is shown at the top of the page, then each figure extracted from the manuscript, or image submitted, is shown, with a figure caption, if available. Glycans identified in the figure or image are then analyzed to extract their semantics and shown below the figure or image. 

### Figure / Image Display

Figure 1 from [Krištić J, et al. (2018)](https://pubmed.ncbi.nlm.nih.gov/29632412/) is shown below. 

<p align="center"><A href="https://extractor.glyomics.org/result/mgi4"><img width="580" height="623" alt="image" src="https://github.com/user-attachments/assets/af592dd2-d7c9-4590-a42c-61b633f41dbb" /></A></p>

In the figure or image display, identified glycans are numbered and clickable, allowing them to be located below the figure or image. 

### Extracted Glycans

Each glycan identified in the figure or image is extracted and analyzed to identify monosaccharides, topological linkages, and the reducing-end monosaccharide. 

<p align="center"><A href="https://extractor.glyomics.org/result/mgi4#glycan-0-17"><img width="600" alt="image" src="https://github.com/user-attachments/assets/f6eb7cab-242e-46a8-9b5d-f75c638ef03b" /></A></p>

Once monosaccharides, topological linkages, and the reducing-end monosaccharide are identified, the glycan is reconstructed, if possible. If no valid reconstruction is possible due to inconsistencies between the identified monosaccharides and linkages, or if the reducing-end could not be identified, then just the glycan composition is provided. Note too that the extracted glycan is first cleaned up, with extra lines or annotations removed, before monosaccharides, topological linkages, and the reducing-end monosaccharide are identified, which can sometimes remove important information, such as the undetermined linkage parts of undetermined structures. For undetermined structures, only the determined part of the structure undergoes semantics extraction. 

If the glycan can be reconstructed as a IUPAC sequence, it is then searched in GlyTouCan to determine whether it has been previously registered. If so, the GlyTouCan accession and the associated WURCS sequence is associated with the glycan. The reconstructed glycan image is shown, along with the GlyTouCan accession, if available, and the IUPAC sequence, WURCS sequence, if available, and a link to the GNOme structure browser. 

The GNOme structure browser link can be used to quickly find the glycan structure, if an IUPAC sequence could not be constructed; to find a similar glycan that is registered in GlyTouCan, if the sequence could not be found; to find glycans with additional undertermined linkage monosaccharides; or to resolve glycan linkage information, which cannot currently be extracted.

Finally, the red and green arrows make it possible to mark each extracted glycan as GOOD or BAD. These annotations are retained with the results and are reflected in the Annotated PDF and Results TSV, if available (PDF-based manuscript submission only). 

