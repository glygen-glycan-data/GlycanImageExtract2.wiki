This page provides a collection of example cases, accompanied by detailed explanations and clearly defined do’s and don’ts for each step outlined in the _Community Curation of Glycan Extraction From Manuscripts_ page. These examples are intended to serve as practical references to help you navigate ambiguous scenarios, make informed annotation decisions, and identify and annotate glycans that may have been missed during the initial extraction process.

If you have any questions, you can refer to our [FAQ.](https://github.com/glygen-glycan-data/GlycanImageExtract2/wiki/Community-Curation-of-Glycan-Extraction-from-Manuscripts#frequently-asked-questions-faq)

### Step 1: Manually Review and Validate Annotated Glycans

**Marking extracted glycan structures GOOD/BAD**

For all correct annotations as shown here, you can mark **GOOD/BAD** by clicking on the **green/red arrow** next to the corresponding image, respectively. This will result in the annotated pdf having green rectangles around correctly annotated images and red rectangles around incorrectly annotated images. You can do this multiple times, for both **GOOD/BAD** annotations which will be marked as +2, +3, or -2, -3 respectively in the TSV file making it easier to differentiate between different types of **GOOD/BAD** annotations.
<p align = "center">
<a href="https://drive.google.com/file/d/17ZeW9VZuVAAX3NnSdsu416h4_2gG_mu0/view?usp=sharing" target="_blank"> <img width="314" height="304" alt="image" src="https://github.com/user-attachments/assets/d432ad71-e95f-4016-bbf5-733eb57c76f7" title="Overview of results page showing GOOD/BAD marking" /> </a> </p>
<br>

Here are a few more examples to show you **GOOD** glycan annotations, so that you can mark them correctly. 


| Image | Description |
|-------|-------------|
| <a href="https://drive.google.com/file/d/1EUXuW5VY_uPc1J-s9FvYgDrZxK5oP50E/view?usp=sharing" target="_blank"> <img src="https://github.com/user-attachments/assets/f5f999c5-ed36-4a6e-81eb-863e24922e6b" width="1000" title="Example of a GOOD annotation"> </a> | <div style="max-width:100px;">The additional branch containing four monosaccharides represents a separate glycan located very close to the main glycan and is correctly excluded in the extracted structure. This is evident because there are **no visible linkages connecting** the two structures. Thus, this is a **GOOD** annotation.</div> |
| <a href="https://drive.google.com/file/d/1Dh-d9tAYbVUs1Lqwp7rpq_w-0Hrz4fvf/view?usp=sharing" target="_blank"> <img src="https://github.com/user-attachments/assets/06e0cd9a-11c2-4d2d-8451-442827590828" width="1000" title="Example of GOOD annotations"> </a> |<div style="max-width:100px;"> These structures are additional examples containing **only the main** glycan structure. Any additional accessory structure displayed alongside the main structure is **excluded**, including the images in the area **above the curly brackets**. Thus, this is a **GOOD annotation**. </div> |
<br> 

<i>As a summary, a few things to keep in mind while marking annotated images as <b>GOOD</b> are:</i>  

- The glycan annotation must include <b>only the main glycan structure</b> – any additional accessory structures are to be excluded to make it a <b>GOOD</b> annotation. 
 
- All the types of monosaccharides are to be represented as is. This means that blue squares (N-acetylglucoamine), green circles (Mannose), yellow circles (Galactose), purple diamonds (Sialic acid) and red triangles (Fucose) are to be <b>represented exactly</b> as is in the annotated image. You will find examples of misrepresentation below which will make it a <b>BAD</b> annotation.  
 
- <b>All</b> the monosaccharides should be present to make a <b>GOOD</b> annotation. Even a single missing monosaccharide makes it a <b>BAD</b> annotation.  

For any incorrect annotations such as missing a few monosaccharides or a branch of a glycan, or any incorrect representation, you can mark **BAD** by clicking on the **red arrow** next to the corresponding image.  Below are a few examples for badly annotated glycans. 

| Image | Description |
|-------|-------------|
| <a href="https://drive.google.com/file/d/11-PKx1CK8SJI-DG8D6G8QY60z8fXlNkZ/view?usp=sharing" target = "_blank"> <img src="https://github.com/user-attachments/assets/0266f836-46a2-4db3-aeb1-2442c7297fa4" width="1000" title="Example of BAD annotations"> </a> | <div style="max-width:100px;">These glycan structures, even though identified correctly are not extracted as such. They are dis-figured and only contain the **number of each type of monosaccharide present**. Thus, this is a **BAD** annotation.</div> |
| <a href="https://drive.google.com/file/d/1WhTXSN2W7vQEOqYyUJ4ib-AQ13CpLU6y/view?usp=sharing" target ="_blank"> <img src="https://github.com/user-attachments/assets/4a0c2e88-09cf-41e8-8297-fcc932e66e03" width="1000" title="Example of a BAD annotation"> </a> |<div style="max-width:100px;"> This glycan has a **missing blue square (N-acetylglucosamine)** in the middle of the extracted structure on the right. Thus, this is a **BAD** annotation. </div> |
| <a href="https://drive.google.com/file/d/1Q8ZcjPBYdYwgEywMVUxRmlWCJuSNyLmN/view?usp=sharing" target="_blank"> <img src="https://github.com/user-attachments/assets/e6765ecf-1d4c-4493-88e7-b7b99de93269" width="1000" title="Example of a BAD annotation"> </a> | <div style="max-width:100px;"> This glycan has an **extra green circle (Mannose)** mistakenly taken from the area above the curly bracket, on the leftmost branch of the extracted structure. Thus, this is a **BAD** annotation. </div> |
| <a href="https://drive.google.com/file/d/1Hihw4tHzb845sVD1Fw4MD1bAcP45djk2/view?usp=sharing" target="_blank"> <img src="https://github.com/user-attachments/assets/ab6f1c9a-577b-4764-a55b-a71da39117d2"  width="1000" title="Example of BAD annotations"> </a> | <div style="max-width:100px;"> These glycan structures have a **misrepresented blue square (GlcNAc)** – they are annotated as blue circles (Glucose) on the right. Thus, these are **BAD** annotations. </div> |
| <a href="https://drive.google.com/file/d/1nysr2U7w2FpsB8ewzRB2JFS0686EXtfN/view?usp=sharing" target="_blank"> <img src="https://github.com/user-attachments/assets/89c80300-103f-4c53-9504-80be9a236b3a" width="1000" title="Example of a BAD annotation"> </a> | <div style="max-width:100px;"> This glycan has the **leftmost branch missing** on the extracted structure. Thus, this is a **BAD** annotation. </div> |
<br> 

In short, any annotated image that is incomplete, misrepresented or have extra monosaccharides are to be marked **BAD**.

### Step 2: Download PDF, TSV and Fill in Missing Annotations

- Raw Annotated PDF, TSV - [PDF](https://drive.google.com/file/d/1pGoQ_cc4u9CUoIWo5nAtHcbrcYdW0X_G/view?usp=sharing), [TSV](https://drive.google.com/file/d/1_1nffoQomTyu_nVwkrXtHJyr81ugGx9_/view?usp=sharing)

- Corrected Annotated PDF, TSV - [PDF](https://drive.google.com/file/d/1Gw-u35zfOBT9IeYnZ0cqQ7u8Osftz7lv/view?usp=sharing), [TSV](https://docs.google.com/spreadsheets/d/1n7PdbpFepQfO23xcZSBydfGyqFsUWfPb/edit?usp=sharing&ouid=108189006406041623624&rtpof=true&sd=true)

We strongly recommend using Adobe Acrobat to edit and add annotations in the PDF. In this step, you will refine image boundaries by correcting any appear incomplete, misaligned or insufficient, and additionally add rectangles around any glycan images that were missed by the model. This step can be sub-divided into two parts: **Correction** and **Addition**.

<i><b>Part 1: Correction</b></i>

Your annotated PDF with all the comments, will look like the following image, in Adobe Acrobat:
<p align = "center">
<a href="" target="_blank"> <img width="514" height="304" alt="image" src="https://github.com/user-attachments/assets/86d74404-d31b-48d5-b87c-9557fb985d80" title="Overview of annotated PDF with comments in Adobe Acrobat" /> </a> </p>
<br>

Green rectangles indicate glycans marked as **GOOD** in Step 1, while red rectangles indicate those marked as **BAD**. Review the glycans within red rectangles and correct their boundaries where necessary.

The example below demonstrates both **correction** and **addition**: a glycan missed by the model is identified, and some red rectangles are incorrectly placed, with boundaries overlapping between two distinct glycans (Fig. A). The corrected boundaries are shown in Fig. B.

To see how boundary correction is performed in Adobe, refer to the GIF after the images.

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
             title="Corrected boundaries">
      </a><br>
      <em>Fig. B. Corrected boundaries</em>
    </td>
  </tr>
</table>
</div>
<br>

To correct a boundary, click on the incorrect red rectangle and adjust it by dragging its edges so that it surrounds only the relevant glycan, without overlapping adjacent structures. If possible, include a small margin around the glycan while ensuring that only the glycan remains within the box. The GIF below demonstrates this process.

<p align = "center">
<a href="" target="_blank"> <img width="450" height="270" alt="image" src="https://github.com/user-attachments/assets/9c791472-6280-49f7-8ded-541aaaa9dc91" title="GIF showing how to correct boundary" /> </a> </p>
<br>

<i><b>Part 2: Addition</i></b>

1. Draw the boundary

On the left toolbar in Adobe Acrobat, select the tool represented by a pencil-like scribble and choose the **Rectangle** option (Fig. C). Draw a rectangle around the missed glycan.
A GIF below demonstrates this step.

<div align="center">
<table>
  <tr>
    <td align="center">
      <a href="" target="_blank">
        <img width="150" height="300"
             src="https://github.com/user-attachments/assets/e56d889e-4735-4186-aee1-ec1f7f261f9d"
             title="Selecting Rectangle Option in Tool Panel in Adobe Acrobat">
      </a><br>
      <em>Fig. C. Selecting Rectangle Option in the Tool Panel <br>in Adobe Acrobat</em>
    </td>
    <td align="center">
      <a href="" target="_blank">
        <img width="400" height="300"
             src="https://github.com/user-attachments/assets/2e5dcd5f-653f-42aa-811b-1d27151c05ba"
             title="Drawing boundary for missed glycan">
      </a><br>
      <em>GIF: Drawing boundary for missed glycan</em>
    </td>
  </tr>
</table>
</div>
<br>


2. Add annotation ID

Right-click on the newly drawn rectangle and select **“Open Pop-Up Note”** (Fig. D). This opens a comment box where you can assign a new ID for the boundary and click **"Post"** (see GIF). The ID should follow the format **"id: GX.Y"** where X is the fig number and Y is the **unique glycan index**. The latter should not overlap with existing IDs generated by the Glycan Image Extractor tool. 

To check this, refer the TSV file for the last assigned ID for the corresponding figure (e.g., Figure 2).
Continue with the next consecutive ID (e.g., G2.78).

<div align="center">
<table>
  <tr>
    <td align="center">
      <a href="" target="_blank">
        <img width="300" height="260"
             src="https://github.com/user-attachments/assets/096f326b-4b9d-48c6-8a24-8e9af1b23625"
             title="Selecting "Open-Pop Up Note">
      </a><br>
      <em>Fig. D. Selecting "Open-Pop Up Note"</em>
    </td>
    <td align="center">
      <a href="" target="_blank">
        <img width="400" height="250"
             src="https://github.com/user-attachments/assets/22eab85b-13f2-454f-ac5c-a2be1ae0d603"
             title="Assigning a new ID for missed glycan">
      </a><br>
      <em>GIF: Assigning a new ID for missed glycan</em>
    </td>
  </tr>
</table>
</div>
<br>



3. Update TSV file

Finally, add the **newly assigned ID** to the **TSV** file (Fig. E) to ensure synchronization between annotations in both files.

<div align="center">
<table>
  <tr>
    <td align="center">
      <a href="" target="_blank">
        <img width="390" height="300"
             src="https://github.com/user-attachments/assets/bfbf4fd6-0921-452f-8691-afb22e539840"
             title="Adding the new ID in the TSV file">
      </a><br>
      <em>Fig. E. Adding the new ID in the TSV file</em>
  </tr>
</table>
</div>
<br>


__****4. Important Rule/Exception****__

Certain types of glycans are more likely to be missed by the model, particularly those with **only one or two linkages between monosaccharides** (see Fig. F and Fig. G). These should be carefully reviewed and annotated by adding bounding boxes and assigning new IDs in the TSV file.

However, single monosaccharides **without** linkages should be **ignored** (no bounding box or TSV entry required).

<div align="center">
<table>
  <tr>
    <td align="center">
      <a href="" target="_blank">
        <img width="290" height="200"
             src="https://github.com/user-attachments/assets/586f8c8f-faf1-4b36-8863-9bb907509707"
             title="Boundary Annotation for Missed Single- and Double-Link Glycans">
      </a><br>
      <em>Fig. F. Boundary Annotation for Missed Single- and <br>Double-Link Glycans (Red rectangles)</em>
    </td>
    <td align="center">
      <a href="" target="_blank">
        <img width="400" height="200"
             src="https://github.com/user-attachments/assets/ac699e2d-f31e-48ae-a7d1-37da4c4b9ab9"
             title="Updating new IDs in the TSV file">
      </a><br>
      <em>Fig. G. Updating new IDs in the TSV file</em>
    </td>
  </tr>
</table>
</div>
<br>

### Step 3: Submit Corrected PDF, TSV

As the final step, you now submit your **PDF** and the **corresponding updated TSV** file via email to **nje@georgetown.edu**
