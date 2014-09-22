# Demo

This page gives an overview on the demo of BMaD for ECML/PKDD 2014.

BMaD provides methods to decompose Boolean matrices into two factor matrices. Additionally, it offers methods to evaluate and visualize the results. It is written in Java.

## Step by Step Boolean Matrix Decomposition

First, we choose and initialize the candidate generator, in this case, we use a generator based on associations. The parameter a threshold for the associations. 

> CandidateGenerator generator = new AssociationGenerator(0.2);


Next, we choose a basis selector, here the greedy algorithm.

> BasisSelector selector = new GreedySelector();


And finally, the combinator to generate the last factor matrix is initialized. We chose here the density-greedy combinator.


> Combinator combinator = New DensityGreedyCombinator();


Next, we import a data set, in this case from an arff file. First load the arff file into an Instances object

> Instances dataInst = new DataSource("data.arff").getDataSet();

The instances need to be set all to the nominal attribute type {0,1} (or {1,0}, the order does not matter, 1 is considered true, 0 as false).

Next, the Instaces are transformed into a !BooleanMatrix object:

> BooleanMatrix original = new BooleanMatrix(dataInst);

Alternatively, you can just generate the !BooleanMatrix object directly:

> BooleanMatrix original = new BooleanMatrix( new byte[][]{
>                 new byte[]{TRUE,FALSE,FALSE,TRUE},
>                 new byte[]{FALSE,TRUE,FALSE,FALSE},
>                 new byte[]{FALSE,FALSE,TRUE,TRUE},
>                 new byte[]{TRUE,FALSE,FALSE,TRUE}

Then, decomposing the matrix can be done by first combining the three steps into one algorithm:

> BooleanMatrixDecomposition bmd = new BooleanMatrixDecomposition(generator, selector, combinator);

and then decompose the matrix with the call

> Tuple<BooleanMatrix, BooleanMatrix> t = bmd.decompose(original, 15);

15 is the dimension of the decomposed matrix, and the resulting Tuple object is just a container for the two resulting matrices. To put them into more meaningful objects, we can do:

> BooleanMatrix c = t_1;
> BooleanMatrix b = t_2;

with c * b = original

To calculate the reconstruction error, we first multiply the matrices:

> BooleanMatrix reconstruction = c.booleanProduct(b);

and calculate the relative reconstruction error:

> double reconstructionerror = original.relativeReconstructionError(reconstruction, onesWeight);

onesWeight is the weight of 1->0 errors relative to 0->1 errors. 

## Example Code: Decompose Matrix and Print Factor Matrix, Original Matrix and Reconstruction

> BooleanMatrixDecomposition algorithm = 
>             new BooleanMatrixDecomposition(
>                 new AssociationGenerator(0.2), 
>                 new FastLoc(),
>                 new CombinatorPipeline(
>                     new DensityGreedyCombinator(), 
>                     new Iter()
>                 ), 
>                 1d
>             );
>        
>         Instances instances = new BooleanMatrix( new byte[][]{
>                 new byte[]{TRUE,FALSE,FALSE,TRUE},
>                 new byte[]{FALSE,TRUE,FALSE,FALSE},
>                 new byte[]{FALSE,FALSE,TRUE,TRUE},
>                 new byte[]{TRUE,FALSE,FALSE,TRUE}
>             }
>         ).toInstances();
>         
>         Instances additionalInstances = new BooleanMatrix( new byte[][]{
>                 new byte[]{FALSE,FALSE,TRUE,TRUE},
>                 new byte[]{TRUE,TRUE,FALSE,FALSE},
>                 new byte[]{FALSE,TRUE,TRUE,FALSE},
>                 new byte[]{TRUE,FALSE,FALSE,TRUE}
>             }
>         ).toInstances();
>         
>         
>          // decompose
>          Tuple<Instances, Instances> t = algorithm.decompose(instances, 2); // 3 = dim of the basis = height of the basis
>                         
>         // notice, that the decompose() method is "the right way round",
>         // from Weka's point of view
>         Instances basisRows = t._2;
>         Instances learnableRepresentation = t._1;
>            
>         // now decompose the second part
>         BooleanMatrix b_additionalLearnableRepresentation = algorithm.compress(
>             new BooleanMatrix(additionalInstances), 
>             new BooleanMatrix(basisRows)
>         );
>         
>         Instances additionalLearnableRepresentation = b_additionalLearnableRepresentation.toInstances();
>         
>         System.out.println("Basis: \n" + b(basisRows));
>         System.out.println("Representation: \n" + b(learnableRepresentation));
>         System.out.println("Reconstruction: \n" + b(learnableRepresentation).booleanProduct(b(basisRows)));
>         System.out.println("Original: \n" + b(instances));


## Example Code: Decompose Matrix and Graphically Compare the Matrices




>                             // load some data
> 			    Instances instances = new DataSource(file).getDataSet();
>                 
> 			    for (double tau = 0.15; tau < 0.25; tau += 0.01) {
> 			        // create boolean matrix decomposition algorithm,
> 			        // consisting of a candidate generator, basis selector,
> 			        // and a combinator
> 			        BooleanMatrixDecomposition algorithm = 
> 			        	new BooleanMatrixDecomposition(
> 			                new AssociationGenerator(tau), 
> 			                new FastLoc(),
> 			                new CombinatorPipeline(
> 			                    new DensityGreedyCombinator(), 
> 			                    new Iter()
> 			                ), 
> 			                1d
> 			            );
>                     
> 			        // decompose
> 			        Tuple<Instances, Instances> t = algorithm.decompose(instances,
> 			        		max(instances.numAttributes() / 100, 8));
>                     
> 			        // notice, that the decompose() method is "the right way round",
> 			        // from Weka's point of view
> 			        Instances basisRows = t._2;
> 			        Instances learnableRepresentation = t._1;
>                     
> 			        // draw the result
> 			        DecompositionLayout.showDecomposition(
> 			            file + " tau = " + tau, 
> 			            instances,
> 			        	learnableRepresentation, 
> 			        	basisRows
> 			        );
> 			        
> 			        // for calculation of errors,
> 			        // convert everything to boolean matrices again
> 			        BooleanMatrix a = new BooleanMatrix(instances);
> 			        BooleanMatrix b = new BooleanMatrix(basisRows);
> 			        BooleanMatrix c = new BooleanMatrix(learnableRepresentation);
> 			        
> 			        // print the reconstruction error
> 			        System.out.println(
> 			            "Relative reconstruction error for tau = " + tau + 
> 			            " = " + 
> 			            a.relativeReconstructionError(c.booleanProduct(b), 1d)
> 			        );
> 			    }

This example executes the method 

> // draw the result
> DecompositionLayout.showDecomposition(
>            file + " tau = " + tau, 
>            instances,
>            learnableRepresentation, 
> 	   basisRows);

This opens a window depicting the decomposition, an example would be this (left: reconstruction, product of the two stripes, red: errors; right: original matrix, teal: Unknown values):
![Example visualization](http://projects.informatik.uni-mainz.de/bmad/raw-attachment/wiki/Demo/demo.png)