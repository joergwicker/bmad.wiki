== Boolean Matrix Decomposition ==

Let B be the two-element Boolean algebra, that is, the set {0, 1} equipped with binary operations <math>\wedge</math> (AND), <math>\vee</math> (OR), and the unary operation <math>\neg </math> (NOT). First, we define the Boolean matrix product. Let <math>A \in \mathbb{b}^{h \times m}</math> and <math>A \in \mathbb{B}^{m \times w}</math> be two Boolean matrices for some natural numbers <math>h, w, m \in N</math>. Their Boolean product <math>(A\circ B)\in \mathbb{B}^{h\times w}</math> is defined as follows:

<math>
  A\otimes B := \left[\bigvee_{k = 1}^{m}A_{i,k}\wedge B_{k,j}\right]_{i,j}.
</math>

Real world data often contains missing values (which we denote by ’?’). We want to allow Boolean matrices with missing values as input for our decomposition algorithms. Given a boolean matrix <math>A \in (\mathbb{B} \cup \{?\})^{h\times w}</math> (possibly with some values missing) and a parameter <math>d \in \{1, . . . , h\}</math>, we want to find factor matrices <math>C \in \mathbb{B}^{h \times d}</math> and <math>B \in \mathbb{B}^{d \times w}</math>, such that the reconstruction <math>C\otimes B </math> is as close to the original matrix <math>A</math> as possible. More precisely, we define the reconstruction error <math>E</math> as follows:

<math>
  E(A, \tilde{A}) := 
    \#\big\{
      (i, j)\in\{1,\dots,h\}\times\{1,\dots,w\}: 
      A_{i, j} \neq ?\,\textrm{and}\, A_{i, j} \neq \tilde{A}_{i, j}
    \big\}
</math>

for <math>A\in (\mathbb{B} \cup \{?\})^{h \times w}}</math> and <math>\tilde{A}\in \mathbb{B}^{h \times w}</math>, that is, the number of entries in <math>\tilde{A}</math> that differ from known values of the matrix <math>A</math>. If all entries of <math>A</math> are known, this error is just the <math>L^1</math> norm of the real-valued difference between <math>\tilde{A}</math> and <math>A</math>. If we want to value different kinds of errors (<math>0 \rightarrow 1</math> vs. <math>1 \rightarrow 0</math>) differently, we can also consider the following measure for the reconstruction error:

<math>
E_c(A, \tilde{A}) := 
    c\cdot\#\big\{(i, j): A_{i, j} = 1 \neq \tilde{A}_{i,j}\big\} + 
          \#\big\{(i, j): A_{i, j} = 0 \neq \tilde{A}_{i,j}\big\}
</math>

for some positive constant <math>c \in \mathbb{R}_{>0}</math>. Large values of <math>c</math> mean that <math>1 \rightarrow 0</math> errors have more weight, while <math>c < 1</math> means that <math>0 \rightarrow 1</math> errors are more important. For <math>c = 1</math> the weighted reconstruction error <math>E_1</math> coincides with the unweighted version <math>E</math>. Using these definitions, a more precise formulation of the Boolean matrix decomposition problem is as follows: given <math>A \in (\mathbb{B} \cup \{?\})^{h\times w}</math>, compression dimension <math>d \in \{1, \ldots , h\}</math> and the weight <math>c \in \mathbb{R}_{>0}</math>, find matrices <math>C\in \mathbb{B}^{h \times d}</math> and <math>B\in \mathbb{B}^{d\times w}</math>, such that the reconstruction error <math>E_c (A,C \otimes B)</math> is minimized. 

The problem is known to be NP-complete for boolean matrices without unknown values (Miettinen, 2008). By obvious reduction, this also holds for the slightly extended problem presented here. Therefore, we do not attempt to solve the problem exactly, but instead consider a family of heuristics suitable for construction of approximate solutions.

== Algorithms ==

We provide an implementation of a family of modular algorithms, which include several algorithms previously proposed by Miettinen et al. As previously, let <math>A\in \mathbb{B}^{w\times h}, d \in \{1, \ldots, h\}</math>  and <math>c>0</math> be the input parameters. Algorithms representable in our framework consist of three subalgorithms, which are more or less independent of each other.

'''Candidate Generation''' First, a set of potential basis patterns is generated from the matrix <math>A</math>. It consists of rows of same width as matrix <math>A</math>. All candidate generation subalgorithms considered here do not use the parameter <math>d</math>, but formally, it’s available at this step.

'''Basis Selection'''  The size of the set generated in the first step is usually much larger than the parameter d. Hence we have to sort out the less meaningful patterns and retain exactly <math>d</math> candidate patterns that are included into the basis matrix <math>B</math> (basis, second factor). Most of subalgorithms discussed here also generate a coarse approximation of the matrix <math>C</math> at this step. In the next step, one can obtain the final version of the matrix <math>C</math> by either refining the approximation, or building <math>C</math> from scratch.

'''Boolean Combination''' In this step, the matrix <math>C</math> (combination, first factor) is constructed. The goal is to represent rows of the original matrix <math>A</math> as Boolean combinations (analogon of linear combination, known from linear algebra) of the basis patterns from the matrix <math>B</math>. Obviously, each row of the matrix <math>A</math> can be represented independently, hence it is enough to specify how to calculate entries of one single row of <math>C</math>.

=== Candidate Generation ===

Subalgorithms of this section generate a candidate matrix <math>K</math>, given the original matrix <math>A</math> and the parameter <math>d</math> (<math>d</math> is not used by algorithms considered here, however).

==== Identity ====

This is a trivial way to generate candidate patterns: if all values are known, one simply declares all rows of <math>A</math> to be candidates. This strategy is reasonable if one assumes that the matrix <math>A</math> already contains the ’pure prototypical patterns’, from which all other patterns arise. For example, in the context of text classification, with words as labels and books as instances, one could speculate that for each topic there is at least one book that treats this topic exclusively, constituting a perfect basis pattern. This strategy is applied in Miettinen’s Loc&Iter algorithm. For the case with missing values, a small modification is necessary. From the definition of the reconstruction error follows that missing values in the second argument are either useless (predicting <math>?\rightarrow ?</math>, which is ignored anyway) or even harmful (predicting <math>0 \rightarrow ?</math> or <math>1 \rightarrow ?</math>, which increases the reconstruction error). Thus, there is no reason to use missing values in the factor matrices. Instead of using rows of A directly as candidate patterns, we modify these rows, replacing all missing values by zeros. Assuming that in third step no missing values are used for the first factor, this leads to a reconstruction matrix that contains no missing values. Thus, boolean matrix decomposition can also be viewed as a gap-filling algorithm.

==== Association ==== 

This is a candidate generation method proposed by Miettinen et al. as first step of their DBP-Algorithm. Let <math>\tau \in [ 0,1 ]</math> be some threshold value. For <math>i,j \in \{1,\ldots ,w\}</math> let

<math>
  \alpha(i\Rightarrow j) := 
    \frac{\#\big\{k\in\{1,\dots,h\}\,: A_{k,i} = 1 = A_{k,j}\big\}}
         {\#\big\{k\in\{1,\dots,h\}\,: A_{k,i} = 1\big\}}
</math>
denote the association between the <math>i</math>-th and the <math>j</math>-th column of the matrix <math>A</math>. The candidate matrix <math>K \in \{0,1\}^{w \times w}</math> is then defined as follows:
<math>
 K_{i, j} := \left\{	
    \begin{array}{ll}
      1 & \textrm{if}\quad\alpha(i\Rightarrow j) \geq \tau \\
      0 & \textrm{otherwise}
    \end{array}
  \right.
</math>

The parameter <math>\tau</math> can be used to control level of confidence. For <math>\tau = 1</math>, in order for the <math>(i, j)</math>-th entry of <math>K</math> to be 1, all of ones contained in the <math>i</math>-th column must also be contained in the <math>j</math>-th column. For <math>\tau = 0</math>, the predicate <math>\alpha(i \rightarrow j)\geq \tau</math> becomes trivially true, yielding a candidates matrix filled with ones. There seems to be no obvious natural choice for <math>\tau</math> , so that the whole algorithm gets parameterized by one more parameter. The quality of the reconstruction strongly depends on the choice of <math>\tau</math>, which can be easily found e.g. by a one-dimensional grid search.

==== Intersection ==== 

For each pair of rows of the matrix <math>A</math>, the minimum is calculated entrywise, yielding a candidate pattern. Due to the same argument as for Identity, all unknowns in the candidate pattern should be replaced by zeroes, i.e. <math>K\in \{0, 1\}^{h^2\times w}</math>:

<math>
  K_{i + (j-1)\cdot h,m} := 
      \begin{cases}
	1  &\textrm{if}\quad A_{i,m} = 1 = A_{j,m} \\
	0  &\textrm{otherwise}
      \end{cases}
,\quad i,j\in\{1,\dots,h\},\,m \in \{1,\dots,w\}.
</math>

=== Basis Selection ===

We now turn to basis selection subalgorithms. These subalgorithms choose exactly d basis rows from the candidate matrix <math>K</math>, which then together form the basis matrix <math>B</math>. All of the algorithms described here produce an approximation of the matrix <math>C</math> as byproduct, which can be used in the next step.

==== Greedy Algorithm ====

This subalgorithm was used as the second step in Miettinen’s DBP algorithm. First, <math>C</math> and <math>B</math> are initialized as zero matrices of required dimensions. Then, for each <math>k \in \{1, \ldots , d\}</math>, the <math>k</math>-th row of <math>B</math> is set to one of the candidate rows from the matrix K, and the <math>k</math>-th column of <math>C</math> is modified accordingly, such that the reconstruction error decreases as much as possible, given all previous basis rows and columns of <math>C</math>. More precisely, for each <math>k</math>, we test all remaining candidate rows <math>\rho</math> as follows: we calculate the potential <math>k</math>-th column of <math>C</math>, by setting:

<math>
  C^\rho_{i, k} := 
    \begin{cases}
      1 & \textrm{if}\quad dE^+_c(\rho, A, \tilde{A}^{[k-1]}, i) > 0 \\
      0 & \textrm{otherwise}
    \end{cases}
  ,\quad i\in\{1,\dots,h\},
</math>

where <math>\tilde{A}^{[k-1]} = C^{[k-1]} \otimes B^{[k-1]}</math> is the approximation obtained in the previous <math>k-1</math> steps, and

<math>
  dE^+_c(\rho, A, \tilde{A}, i) := 
    c\cdot\#\{
      j: \rho_j = 1, 
      \tilde{A}_{i,j} = 0, 
      A_{i, j} = 1\} - \#\{j: \rho_j = 1, 
      \tilde{A}_{i, j} = 0, A_{i,j}=0
    \}
</math>

the change of the reconstruction error wrt. <math>A</math> in case of inclusion of the candidate <math>\rho</math> into the <math>i</math>-th row of approximation matrix <math>A</math>. Then we set

<math>
 B^{[k]}_{k, \bullet} = \rho^\ast := 
      argmax_{\rho\in K} 
        \sum_{i=1, C^\rho_{i, k} = 1}^h 
          dE^+_k(\rho, A, \tilde{A}^{[k-1]},i)
</math>

<math>
  C^{[k]}_{\bullet, k} = C^{\rho^*}_{\bullet, k},
</math>

where <math>M_{k,\cdot}</math> and <math>M_{\cdot, k}</math> denotes <math>k</math>-th row, resp. <math>k</math>-th column of a matrix <math>M</math>.

==== Local Search ====

This is an improved version of the previous subalgorithm, used by Miettinen in the second step in his Loc&Iter algorithm. It starts basically just as the greedy algorithm, but instead of terminating after a single pass, it iterates over <math>k \in \{1, \ldots, d\} </math> repeatedly, each time attempting to replace the <math>k</math>-th basis row of <math>B</math> by another candidate row, given all other rows of <math>B</math>, and all entries of <math>C</math>, except those in the <math>k</math>-th column. It terminates, when the reconstruction error does not decrease any more.


==== Minor variations of the local search ====

Several minor modifications of the local search are possible. For example, we augmented the algorithm by a preprocessing step, in which we calculate
<math>
  P_\rho := 
    \big\{
      j\in\{1,\dots,h\}\,:
      \,dE^+_c(\rho, A, 0_{h\times w}, j) > 0
    \big\}.
</math>

This set contains those rows of <math>A</math> (their indices, to be more precise), for which the candidate ρ is ’potentially rather useful’, in the sense that the corresponding entry of <math>C^\rho</math> would be set to <math>1<math> for <math>k=1</math> (that is, <math>\rho</math> is useful if one ignores all other candidates). When calculating <math>C^{\rho}_{i,k}</math> for <math>k > 1</math>, we simply set all entries for <math>i \notin P_\rho</math> to zero. We thus ignore the theoretical possibility, that a candidate that is harmful by itself can become useful after inclusion of other candidates. This modification does not seem to affect the quality of the basis, but enables us to omit some of the unnecessary calculations.

== Representing vectors as combinations of basis vectors ==

The input for algorithms in this step consists of the original matrix <math>A</math>, the basis matrix <math>B</math>, and the approximation of matrix <math>C</math>, generated as byproduct in the second step. The goal is to improve (or to build from scratch) the matrix <math>C</math>, which describes how rows of matrix <math>A</math> can be expressed as boolean combinations of the basis rows. A trivial algorithm could just return <math>C</math> (which worked sufficiently well with Association+Greedy in Miettinen’s DBP). We consider several other possibilities. As mentioned before, it suffices to specify how a single row of <math>A</math> is reconstructed. Hence we assume withoul loss of generality that <math>A</math> and <math>C</math> are row vectors.

=== Iter ===

This subalgorithm is the final step in Miettinen’s Loc&Iter algorithm. It keeps the matrix <math>C</math> from the previous step. It iterates multiple times over entries of <math>C</math>, and uses <math>dE^+_c</math> to check if flipping an entry decreases the reconstruction error. The iteration terminates, if no changes are made during one iteration over all entries of <math>C</math>. Note that this subalgorithm can always be executed after every other boolean combination algorithm, because it just does nothing in the worst case, but possibly finds some improvements, overseen by the preceeding boolean combination subalgorithm.

=== Cover-greedy algorithm ===

One can also reconstruct the matrix <math>C</math> from scratch. We start with an empty row <math>C</math>. Then we repeatedly search a basis row <math>\rho</math> that maximizes <math>dE^+_c(\rho, A, \tilde{A},1)</math>, given all previously included basis rows. If the value of <math>dE^+_c(\rho, A, \tilde{A},1)</math> is positive, we set the corresponding entry of <math>C</math> to 1, and search for the next <math>\rho</math>. If this value is negative, we stop the process.

=== Density-greedy algorithm ===

The previous algorithm has it’s weaknesses, as illustrated by the following example. Consider

<math>
 B := 
   \left[
     \begin{matrix}
       1 & 0 & 0 & 0 \\ 
       0 & 1 & 0 & 0 \\ 
       0 & 0 & 1 & 0 \\ 
       1 & 1 & 1 & 1
     \end{matrix}
   \right]
</math>

<math>
  A := 
    \left[
      \begin{matrix}
        1 & 1 & 1 & 0
      \end{matrix}
    \right].
</math>

Obviously, the matrix A can be represented by rows of the matrix <math>B</math> (OR-ing first three basis rows). The cover-greedy algorithm, however, would calculate

<math>
 dE^+_1\left([1\qquad 1\qquad 1\qquad 1 ], [1\qquad 1\qquad 1\qquad 0], [0\qquad 0\qquad 0\qquad 0],1\right)=3-1=2>1
</math>

include the last basis row, and then terminate yielding a suboptimal solution. Also note that postprocessing this suboptimal solution with the Iter would not improve it. To avoid this, instead of minimizing the reconstruction error itself in each step, we maximize the reconstruction error improvement density:

<math>
dens_c(\rho, A, \tilde{A}) :=
\begin{cases}
\frac{c_1 - c_2}{c_1 + c_2}&\text{if defined} \\
-1 & \text{if denominator is 0}
\end{cases},
</math>

with

<math>
c_1 =c\cdot\#\{j: \rho_j = 1, \tilde{A}_{j} = 0, A_{j} = 1\}
</math>

and

<math>
c_2 = \#\{j: \rho_j = 1, \tilde{A}_{j} = 0, A_{j} = 0\}
</math>

Again considering the example, we calculate:

<math>
 dens_1\left([1\qquad 1\qquad 1\qquad 1 ], [1\qquad 1\qquad 1\qquad 0], [0\qquad 0\qquad 0\qquad 0],1\right)=\frac{3-1}{3+1}=\frac{1}{2}
</math>

and on the other hand

<math>
 dens_1\left([1\qquad 0\qquad 0\qquad 0 ], [1\qquad 1\qquad 1\qquad 0], [0\qquad 0\qquad 0\qquad 0],1\right)=\frac{1-0}{1+0}=1
</math>

That means that basis rows with a single 1 are preferred to the row with four 1’s, therefore this greedy algorithm would generate the exact solution. In general, this greedy algorithm proceeds in many smaller steps, preferring ’environment friendlier’ basis vectors with few 1’s to those basis vectors with many 1’s. This algorithm can be used to generate a good initial guess for Iter.