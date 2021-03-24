
  <div >
            <h1 class = "titre"> Solver of Mixed-Integer Quadratic Programs (SMIQP) </h1>
</div>

<div> 
         <p><a href="#scope"> SMIQP </a> </p>
<p><a href="#soft"> Software</a> </p>
<p><a href="#install"> Installation</a> </p> 
      <p><a href="#Format">Files format</a> </p> 
  <p><a href="#References"> References</a> </p>
 </div>



  <p>
  </p><hr width="100%">
    <p><a name="scope"></a> <b>Solver of Mixed-Integer Quadratic Programs (SMIQP) </b></p>
  <p> SMIQP is an open-source C code for solving general MIQCQP (Mixed Integer Quadratically Constrained Quadratic Programs) problems of the form:
<div>
<table>
           <tr> <td>  </td><td>  </td><td> Min </td> <td> f(x) = x<sup>t</sup> Q<sub>0 </sub> x + c<sup>t</sup> x</td> </tr>
                <tr> 
                 <td> (MIQCP<sub>m</sub>) </td> <td>  </td><td>s.t. </td> <td> 
		        <table>
                        <tr> <td> x<sup>t</sup> Q<sub>r </sub> x +c <sub>r </sub><sup>t</sup> x = bq<sub>r</sub> </td> <td>  </td> <td>  <i> r=1, ..., mq : mq quadratic equalities </i></td> </tr>
                       	<tr> <td> x<sup>t</sup> Q<sub>r </sub> x +c <sub>r </sub><sup>t</sup> x &le; bq<sub>r</sub> </td> <td>  </td> <td> <i> r=mq+1, ..., (mq+pq) : pq quadratic inequalities </i></td> </tr>
                       <tr> <td> 0 &le; l &le; x &le; u </td> <td> </td> <td> <i> n positive and lower and upper bounded variables </i> </td> </tr>
                        <tr> <td> x<sub>i</sub> &isin; N </td> <td></td> <td> <i> i=1,..,nb_int integer variables </i></td> </tr>
			<tr> <td> x<sub>i</sub> &isin; R </td> <td></td> <td> <i> i=nb_int,...,n real variables </i></td> </tr>
			</table> 
                </td>		                    
	      </tr>
</table>
</div>

<p > Where Q, Aq<sub>r</sub>, Dq<sub>r</sub> &isin; S<sub>n</sub> , c,c<sub>r</sub> &isin; R<sup>n</sup> ,bq &isin; R<sup>mq</sup>,  eq &isin; R<sup> pq</sup>, A &isin; M<sub>mxn</sub> , b &isin; R<sup>m</sup> , D &isin; M<sub>pxn</sub> , e &isin; R<sup>p</sup> ,  &ell;     &isin; R<sup>n</sup>, and u   &isin; R<sup>n</sup>,


</p>

<hr width="100%">
 
 <p><a name="soft"></a> <b>Software </b></p>
  

SMIQP is a software package for solving quadratic optimisation problems with mixed-integer variables. This project is a C code that uses <a href="https://github.com/coin-or/Csdp"> CSDP </a>, the <a href="https://www-user.tu-chemnitz.de/~helmberg/ConicBundle/Manual/index.html"> Conic Bundle Library, </a> and <a href="https://coin-or.github.io/Ipopt/"> Ipopt </a> subroutines. It can also use Cplex, Scip as sub-solvers. The solver is the implementation of algorithm MIQCR of Billionnet, Elloumi and Lambert [1-8]. It is available under the EPL (Eclipse Public License) open-source license.
Authors of the code and project manager: Amélie Lambert. <br/>

<hr width="100%">

 <p><a name="install"></a> <b>Installation </b></p>
For installation (from sources) instruction see INSTALL file. More information on SMIQP installation and usage can be found <a href="install.html"> here </a>, or you can download a <a href="http://cedric.cnam.fr/~lamberta/smiqp/tutorial_smiqp.pdf" > short tutorial </a>. </a> <br/>
   

<hr width="100%">
 
   
<div align="left">
    <p>
      <a name="Format"></a><b>Files format</b>&nbsp; </p>
    
  </div>

 <blockquote> 
<b>           
n nb_int 0 0 mq pq<br/>
u<br/>
u<sub>1</sub>, u<sub>2</sub>... u<sub>n</sub><br/>
l<br/>
l<sub>1</sub>, l<sub>2</sub>... l<sub>n</sub><br/>
Q<br/>
nnzQ<sub>0</sub><br/>
i j q<sub>0ij</sub><br/>
C<br/>
nnzc<sub>0</sub><br/>
i c<sub>0i</sub><br/>
Aq<br/>
nnzQ<sub>r</sub> + nnzc<sub>r</sub> r=1..mq<br/>
r 0 i+1 c<sub>ri</sub><br/>
r i+1 j+1 q<sub>rij</sub><br/>
bq<br/>
nnzb<sub>r</sub> r=1..mq<br/>
r i b<sub>ri</sub><br/>
Dq<br/>
nnzQ<sub>r</sub> + nnzc<sub>r</sub> r=1,..,pq <br/>
r 0 i+1 c<sub>ri</sub> <br/>
r i+1 j+1 q<sub>rij</sub><br/>
eq<br/>
nnze<sub>r</sub> r=1..pq<br/>
r i e<sub>ri</sub><br/>
</b>
</blockquote> 
</h4>

where <b> nnzM </b> is the number of non zero elements of matrix/vector <b>M</b>.   


<p> An example is available  <a
  href="example_smiqp.html"> here </a> &nbsp; </b> </p>

  <div align="left">
  
<p><a name="References"></a> <b>References</b></p>

<p> [1] S. Elloumi and A. Lambert. <i> Global solution of non-convex quadratic=ally constrained quadratic programs </i> Optimization Methods and Software 34 (1): 98-114, (2019) <a href="https://doi.org/10.1080/10556788.2017.1350675" > DOI:10.1080/10556788.2017.1350675 </A>
  </p>
<p> [2] A. Billionnet, S. Elloumi, A. Lambert and A. Wiegele. <i>Using a conic bundle method to accelerate both phases of a quadratic convex reformulation</i> Informs Journal on computing. 29 (2), 318-331 (2017) <a href="https://doi.org/10.1287/ijoc.2016.0731">DOI:10.1287/ijoc.2016.0731</a> </p>
    <p> [3] A. Billionnet, S. Elloumi and A. Lambert. <i> Exact quadratic convex reformulations of mixed-integer quadratically constrained problems </i> Mathematical Programming serie A. 158 (1), 235-266 (2016) <a href="https://doi.org/10.1007/s10107-015-0921-2" > DOI:10.1007/s10107-015-0921-2 </a>
</p>
<p> [4] A. Billionnet, S. Elloumi and A. Lambert. <i> A Branch and Bound algorithm
 for general mixed-integer quadratic programs based on quadratic convex
 relaxation</i>, Journal of Combinatorial Optimization. 28(2), 376-399 (2015) <a href="https://doi.org/10.1007/s10878-012-9560-1" > DOI:10.1007/s10878-012-9560-1 </A> </li>
<p/>
  <p> [5] A. Billionnet, S. Elloumi and A. Lambert. <i> An efficient compact
quadratic convex reformulation for general integer quadratic programs. </i>
Computational Optimization and Applications. (54) 141-162, 2013 <a href="https://doi.org/10.1007/s10589-012-9474-y"> (DOI: 10.1007/s10589-012-9474-y) </a>
</p>
  <p> [6] A. Billionnet, S. Elloumi and A. Lambert. <i> Extending the QCR method
to general mixed integer programs. </i> Mathematical
Programming (series A). vol. 131( 1), pp. 381-401,
 2012. <a href="https://doi.org/10.1007/s10107-010-0381-7"> DOI: 10.1007/s10107-010-0381-7} </a> </p>
 <p> [7] A. Lambert. <i> R&eacute;solution de programmes quadratiques en
nombres entiers. </i> Th&egrave;se de Doctorat en informatique, CEDRIC,
(2009). <a href="http://cedric.cnam.fr/~lamberta/these_amelie_lambert.pdf"> PhD thesis </a>
</p>
  <p> [8] A. Billionnet, S. Elloumi and A. Lambert. <i> Linear Reformulations
of Integer Quadratic Programs</i>.  MCO 2008, Metz, september 8-10, pp. 43-51,
2008.  <a href="http://cedric.cnam.fr/~lamberta/bbl_bil.pdf"> (pdf) </a>
</p>
