The following is the process followed for doing a new release of MOCCASIN:

1. Update definition of `\filedate` near top of `sbmlpkgspec.cls`
2. Update version number in `VERSION.txt`
3. Update version number in the documentation file, `sbmlpkgspec-doc.tex`, and regenerate the PDF file
4. Update `NEWS.txt` and `NEWS.md`
5. Update `README.md`
6. Commit all changes to branch `master`
7. Do release on github
8. Make Zenodo release
9. Get Zenodo release DOI
10. Update `README.md` places where Zenodo DOI is mentioned