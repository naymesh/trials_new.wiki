```
buildDescendantTree(rootGermplasm) {
    descendants = findDescendants(rootGermplasm)
    rootGermplasm.addDescendants(descendants) 
    forEach (d in descendants) {
        buildDescendantTree(d)
    }
}
 
findDescendants (rootGermplasm) {
	
	allCandidates = find all germplasm records where gpid1 = rootGermplasm.gid OR gpid2 = rootGermplasm.gid

	descendants = empty array

	forEach (candicateDescendant in allCandidates) {

		if (candicateDescendant is generative: gnpgs > 2) {

			if (candicateDescendant.gpid1 == rootGermplasm.gid OR candicateDescendant.gpid2 == rootGermplasm.gid) {
				add candicateDescendant to descendants array
			}
		}

		else if (candicateDescendant is derivative: gnpgs = -1 ) {

			if (candicateDescendant.gpid2 == rootGermplasm.gid) {
				add candicateDescendant to descendants array
			}
		}

		else if (candicateDescendant is maintenance germplasm : check the methodType = MAN) {

			if (candicateDescendant.gpid2 == rootGermplasm.gid) {
				add candicateDescendant to descendants array
			}
		}
	}
	return descendants
}
```
