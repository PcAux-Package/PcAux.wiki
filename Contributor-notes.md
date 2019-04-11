This page includes some information for new contributors to the PcAux project. 

Here are some good ways to begin contributing: 

* Post issues - either bug reports or feature requests. 
* Comment on issues - keep the discussion going by asking for clarification or proposing implementation on open issues.  
* Post reproducible examples - certain issues may need to be elucidated by posting a minimally reproducible example, called a reprex. You can use the `reprex` package, but are not required to. 
* Send pull requests - potential new features or bug fixes can be submitted in the form of a pull request. The etiquette for submitting pull requests is discussed in some detail below. 

To submit a pull request to the PcAux project: 

* Fork the PcAux repository to your user repository 
* Create a feature branch (preferably named in accordance to the bug/feature you are addressing). 
* Make the necessary change in your user fork of PcAux and push the changes to your feature branch. 
* Check that the package still works after you have made your changes using either `R CMD check` or `devtools::check()`
* Submit a pull request to the main PcAux repository by proposing to merge your fork's feature branch to the development branch of PcAux.
* When you make your pull request, please make certain that it addresses _only_ _one_ issue. Make sure to reference the issue number you are addressing, as well. 
* A PcAux team member will review your pull request and likely make comments or ask for additional changes. 
* Once all of the changes have been approved, the reviewing PcAux team member will merge the pull request to the development branch of PcAux.  
