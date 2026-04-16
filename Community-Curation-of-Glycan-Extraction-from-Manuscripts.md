**Submit results for improvement**

Welcome. This platform enables you to contribute to the enhancement of the Glycan Image Extractor. Your curated submissions help refine our models and improve overall performance.

This tool supports the extraction and annotation of glycan images from open-access scientific literature as well as user-uploaded PDF documents. Your contributions support the long-term goal of building a unified and accessible repository of glycan structures.
This page includes **helpful hyperlinks**, **example images** and **step-by-step instructions** that will guide you through the process. You can also refer to the **FAQs** at the end for any questions you may have.

**Workflow Overview:**

By following the three steps outlined below, you can contribute to our community-curated repository of manually annotated glycan images:

1. **Review and label:** Mark each extracted glycan structure as **GOOD** or **BAD** based on the annotation quality.
2. **Correct and Update:** Update the annotated PDF and the corresponding TSV file to reflect corrections and add any missing annotations.
3. **Submit Curations:** Submit the finalized curated PDF and TSV files.

These annotations serve as gold-standard training data for our YOLO model and are essential for improving the accuracy and performance of the Glycan Image Extractor.

**Additional Guidance**


For a more detailed explanation of edge cases along with visual explanation of each step discussed below, please refer to [[Illustrative Examples for Community Curation of Glycan Extraction from Manuscripts]]

**Step 1: Manually Review and Validate Annotated Glycans**

On the results page of your job submission, you will see all figures extracted from the document, along with their corresponding extracted glycans, each presented and annotated individually (Fig a). You now mark each extracted glycan **GOOD/BAD** by clicking on the **green/red arrow** next to the corresponding glycan structure for correct/incorrect annotation (Fig b). 

The detailed explanation on determining whether to mark annotations **GOOD/BAD** can be found under [Step 1.](https://github.com/glygen-glycan-data/GlycanImageExtract2/wiki/Illustrative-Examples-for-Community-Curation-of-Glycan-Extraction-From-Manuscripts#step-1-manually-review-and-validate-annotated-glycans)

<div align="center">
<table>
  <tr>
    <td align="center">
      <a href="https://drive.google.com/file/d/17LLXtJCXW278B6TpQ3IFFISd5q3VA9dG/view?usp=sharing" target="_blank">
        <img width="567" height="300"
             src="https://github.com/user-attachments/assets/7b0dfe89-659a-401a-af4d-191200edaa1d"
             title="Overview of result page showing annotated glycans">
      </a><br>
      <em>Fig a: Result page showing annotated glycans</em>
    </td>
    <td align="center">
      <a href="https://drive.google.com/file/d/17ZeW9VZuVAAX3NnSdsu416h4_2gG_mu0/view?usp=sharing" target="_blank">
        <img width="314" height="304"
             src="https://github.com/user-attachments/assets/d432ad71-e95f-4016-bbf5-733eb57c76f7"
             title="Overview of results page showing GOOD/BAD marking">
      </a><br>
      <em>Fig b: GOOD/BAD marking interface</em>
    </td>
  </tr>
</table>
</div>
<br>


**Step 2: Download PDF, TSV and Fill in Missing Annotations**

- Raw Annotated PDF, TSV - [PDF](https://drive.google.com/file/d/1pGoQ_cc4u9CUoIWo5nAtHcbrcYdW0X_G/view?usp=sharing), [TSV](https://drive.google.com/file/d/1_1nffoQomTyu_nVwkrXtHJyr81ugGx9_/view?usp=sharing)

- Corrected Annotated PDF, TSV - [PDF](https://drive.google.com/file/d/1Gw-u35zfOBT9IeYnZ0cqQ7u8Osftz7lv/view?usp=sharing), [TSV](https://docs.google.com/spreadsheets/d/1n7PdbpFepQfO23xcZSBydfGyqFsUWfPb/edit?usp=sharing&ouid=108189006406041623624&rtpof=true&sd=true)

We strongly recommend using **Adobe Acrobat** to edit and add annotations in the PDF. In this step, you will refine glycan annotations by correcting inaccurate boundaries and adding annotations for missed glycans in the provided PDF and TSV files.

<b>- Correction</b>: Adjust incorrectly placed boundaries to accurately enclose individual glycans.

<b>- Addition</b>: Identify missed glycans, draw new boundaries, assign unique IDs, and update the TSV file accordingly.

       Note: Glycans with one or two linkages are commonly missed and should be annotated. Single monosaccharides without linkages should be ignored.

The example below demonstrates both **correction** and **addition**: a glycan **missed** by the model is **identified**, and some red rectangles are incorrectly placed, with **boundaries overlapping** between two distinct glycans (Fig. A). The corrected boundaries are shown in Fig. B. The new boundary added has a new unique ID for the glycan which is updated in the TSV as well (Fig. C.) 

A more detailed explanation on how to edit and add boundaries, as well as adding unique IDs to glycans are explained in [Step 2.](https://github.com/glygen-glycan-data/GlycanImageExtract2/wiki/Illustrative-Examples-for-Community-Curation-of-Glycan-Extraction-From-Manuscripts#step-2-download-pdf-tsv-and-fill-in-missing-annotations) 

<div align="center">
<table>
  <tr>
    <td align="center">
      <a href="" target="_blank">
        <img width="300" height="200"
             src="https://github.com/user-attachments/assets/ade5f61c-c7a0-494b-abea-de6398fefd72"
             title="Arrows highlighting glycans with incorrect and missing boundaries">
      </a><br>
      <em>Fig. A. Annotated glycans with incorrect and missing boundaries</em>
    </td>
    <td align="center">
      <a href="" target="_blank">
        <img width="300" height="200"
             src="https://github.com/user-attachments/assets/87dac807-785b-4914-982d-f7153b6ae333"
             title="Corrected and Added boundaries">
      </a><br>
      <em>Fig. B. Corrected and Added boundaries</em>
    </td>
    <td align="center">
      <a href="" target="_blank">
        <img width="290" height="200"
             src="https://github.com/user-attachments/assets/bfbf4fd6-0921-452f-8691-afb22e539840"
             title="Adding the new ID in the TSV file">
      </a><br>
      <em>Fig. C. Adding the new ID in the TSV file</em>
   </td>
</table>
</div>
<br>

**Step 3: Submit Corrected PDF, TSV**

As the final step, you now submit your **PDF** and the **corresponding updated TSV** file via email to **nje@georgetown.edu**