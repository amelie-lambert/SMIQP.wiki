   <div >
            <h1 class = "titre"> Example</h1>
</div>
<div>
<b> Example </b> <br/>
Let (MIQCP<sub>e</sub>) be an instance with 2 integer, 2 real variables and one quadratic inequality constraint: <b/>

<table>
    <tr> <td>  </td><td> Min </td> <td> f(x) = </td>  <td> 
     <table  border>
      <tr> <td> </td><td> </td><td> -7</td><td>3  </td> <td> -15 </td><td> -4 </td><td> </td><td>  </td></tr>
      <tr> <td>x<sup>t</sup> </td> <td> </td><td>3 </td><td>-14  </td><td> -7 </td><td> -13 </td><td> </td><td> x </td></tr>
      <tr> <td> </td><td> </td><td> -15</td><td> -7 </td><td>8 </td><td>7  </td><td> </td><td>  </td></tr>
      <tr><td> </td><td> </td><td> -4</td> <td>-13  </td><td>7  </td><td> 12 </td><td> </td><td>  </td></tr>
       </table>
      </td> <td >+ </td> <td>
       <table border>
        <tr> <td > 15 </td> <td> </td><td> </td></tr>
        <tr> <td>10 </td><td> </td> <td> x </td></tr>
        <tr> <td>-7 </td><td> </td> <td> </td></tr>
         <tr> <td> -4</td> <td> </td><td> </td> </tr>
         </table> </td> </tr>
<tr> <td>(MIQCP<sub>e</sub>) </td><td> s.t. </td> <td> </td> <td>
		        <table>
                        <tr> <td> 5 x<sub>1</sub>x<sub>2</sub> + 3x<sub>3</sub><sup>2</sup> + 2x<sub>4</sub><sup>2</sup>+ x<sub>2</sub> + 8 x<sub>3</sub> +  4x<sub>4</sub> &le; 95  </td> </tr>
                        <tr> <td> 0 &le; x<sub>i</sub> &le; 10 i &isin; {1,...,4} </td></tr>
			<tr> <td> x<sub>1</sub>, x<sub>2</sub> &isin; N </td> </tr>
			<tr> <td> x<sub>3</sub>, x<sub>4</sub> &isin; R </td> </tr>
			</table> </td>		                    
		</tr>
             </table>

<br/>
<br/>
</b>
The associated file format is the following:
<br/>
<b>
<h4 class = "police_diff"> 
<blockquote>  
4 2 0 0 1 0<br/>
u<br/>
10 10 10 10<br/>
l<br/>
0 0 0 0<br/>
Q<br/>
Q<br/>
16<br/>
0 0 -7<br/>
0 1 3<br/>
0 2 -15<br/>
0 3-4<br/>
1 0 3<br/>
1 1 -14<br/>
1 2 -7<br/>
1 3 -13<br/>
2 0 -15<br/>
2 1 -7<br/>
2 2 8<br/>
2 3 7<br/>
3 0 -4<br/>
3 1 -13<br/>
3 2 7<br/>
3 3 12<br/>
c<br/>
4<br/>
0 15<br/>
1 10<br/>
2 -7<br/>
3 -4<br/>
Dq<br/>
10<br/>
0 0 2 0.5<br/>
0 0 3 4.0<br/>
0 0 4 2.0<br/>
0 1 2 2.5<br/>
0 2 0 0.5<br/>
0 2 1 2.5<br/>
0 3 0 4.0<br/>
0 3 3 3.0<br/>
0 4 0 2.0<br/>
0 4 4 2.0<br/>
eq<br/>
1<br/>
0 95<br/>   

<blockquote> 
</h4>
</b>
</div>



<b> Remarks: </b> <br/>
<ol>
<li> Each index start from 0, exept for matrices Q<sub>r</sub> of quadratic constraints. </li>
<li> Each non-zero term of the matrix Q has to be written in the file. If Q is
not symmetric, SMIQP rewrites Q as matrix Q' where Q'= (Q+Q<sup>t</sub>)/2. </li>
<li> If there is no real variable, it nb_int equals to n. </li>
<li>If there is not equality or inequality constraints do not put the
corresponding lines in the
instance file. </li>
</ol>

<br/>
<br/>
