---
tags:
  - cs231n
  - lec
type: lecture-note
pdfs:
  - "[[cs231n_2017_lecture5.pdf]]"
---
```dataviewjs
// Read the pdfs property from the current note's frontmatter
const pdfs = dv.current().pdfs;
if (pdfs && pdfs.length) {
	dv.paragraph("Debug: Found PDF links in frontmatter:"); 
	// Create a container element with a specific class for styling
	let container = dv.el("div", "", {cls: "pdf-links-container"});
	
	// Loop through each PDF link and add it to the container
	pdfs.forEach(pdf => {
		// Create a link element for the PDF
		let tempDiv = document.createElement("div");
		tempDiv.innerHTML = pdf;
		let linkEL = tempDiv.firstChild;
		container.appendChild(linkEL);
	});
} else { 
	dv.paragraph("Debug: No PDF links found in frontmatter."); 
}

```





Convolutional layers
- Filter/kernel
- Stride, pad
- Depth
- Design choices
Pooling layers
- No parameters
- Stride, filter
- Maxpooling, downsampling
FCN