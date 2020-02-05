This page will discuss some of the more advanced features in UniDec.

# Native Charge Tools

The charge state of larger ions typically depends on their surface area. For a native protein complex, assuming we have a well-folded and reasonably globular protein, we can calculate the predicted charge state from a given mass based on fits to experimental data (https://doi.org/10.1073/pnas.0910126107). UniDec uses the equation: AvgZ = 0.0467 m^(0.533).

The Native Charge Tools calculates how far the actual charge states deviate from the predicted native charge, which we call the Native Charge Offset. Ions with an offset near 0, typically +/- 3, have charge states that resemble native globular proteins. 

Ions with negative offsets have lower charges than you would expect for a native complex. This is potentially because they are CID products that have lost charge due to ejection of highly charged monomers (asymmetric dissociation). In this case, the UniDec Native Charge Tools allows you to put in the mass of the ejected monomer, the number of lost monomers (N), and the width of the charge range you want to extract. You can then reconstruct the starting distribution prior to CID. 

Ions with higher offsets are likely unfolded in solution or have more extended conformations and thus acquire more charge during ESI. 

In any case, you can extract specific slices of the charge offsets to isolate parts of the Mass vs. Charge space that have similar charge offsets but different charges. This allows you to separate folded from unfolded proteins or different CID products. 