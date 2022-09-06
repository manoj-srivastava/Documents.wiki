`
<ul id="techdocs">
<li><span class="caret">Technical Documents</span>
<ul class="nested">
  <li><a href="wiki/TechDocs/TechnicalDetails.md">Developer Docs</a></li>
  <li><a href="wiki/TechDocs/Architecture.md">Architecture</a></li>
   <li><a href="wiki/TechDocs/PhysicalArchitecture.md">Physical Architecture</a></li>
   <li><a href="wiki/TechDocs/TechStacks.md">Tech Stack</a></li>
 </ul>  
</ul>


<ul id="KPIs">
<li><span class="caret">Scrum KPI/span>
<ul class="nested">
  <li><a href="wiki/scrum-kpi/scrum-dir.md">DIR</a></li>
  <li><a href="wiki/scrum-kpi/scrum-dsr.md">DSR</a></li>  
  <li><a href="wiki/scrum-kpi/scrum-AverageResolutiontime.md">Average Resolution Time</a></li>  
  <li><a href="wiki/scrum-kpi/scrum-CodeBuildTime.md">Code Build Time</a></li>  
  <li><a href="wiki/scrum-kpi/scrum-CycleTime.md">DIR</a></li>
  
  <li><a href="wiki/scrum-kpi/scrum-dsr.md">DSR</a></li>
  <li><a href="wiki/scrum-kpi/scrum-dir.md">DIR</a></li>
  <li><a href="wiki/scrum-kpi/scrum-dsr.md">DSR</a></li>
  <li><a href="wiki/scrum-kpi/scrum-dir.md">DIR</a></li>
  <li><a href="wiki/scrum-kpi/scrum-dsr.md">DSR</a></li>
  <li><a href="wiki/scrum-kpi/scrum-dir.md">DIR</a></li>
  <li><a href="wiki/scrum-kpi/scrum-dsr.md">DSR</a></li>
  <li><a href="wiki/scrum-kpi/scrum-dir.md">DIR</a></li>
  <li><a href="wiki/scrum-kpi/scrum-dsr.md">DSR</a></li>
  <li><a href="wiki/scrum-kpi/scrum-dir.md">DIR</a></li>
  <li><a href="wiki/scrum-kpi/scrum-dsr.md">DSR</a></li>
  <li><a href="wiki/scrum-kpi/scrum-dir.md">DIR</a></li>
  <li><a href="wiki/scrum-kpi/scrum-dsr.md">DSR</a></li>
  <li><a href="wiki/scrum-kpi/scrum-dir.md">DIR</a></li>
  <li><a href="wiki/scrum-kpi/scrum-dsr.md">DSR</a></li>
  <li><a href="wiki/scrum-kpi/scrum-dir.md">DIR</a></li>
  <li><a href="wiki/scrum-kpi/scrum-dsr.md">DSR</a></li>
  <li><a href="wiki/scrum-kpi/scrum-dir.md">DIR</a></li>
  <li><a href="wiki/scrum-kpi/scrum-dsr.md">DSR</a></li>
  <li><a href="wiki/scrum-kpi/scrum-dir.md">DIR</a></li>
  <li><a href="wiki/scrum-kpi/scrum-dsr.md">DSR</a></li>
</ul>
<li>
<li><span class="caret"><a href="wiki/TechDocs/TechnicalDetails.md">Technical Details</a></span>
<ul class="nested">
  <li>Water</li>
  <li>Coffee</li>
  <li><span class="caret">Tea</span>
	<ul class="nested">
	  <li>Black Tea</li>
	  <li>White Tea</li>
	  <li><span class="caret">Green Tea</span>
		<ul class="nested">
		  <li>Sencha</li>
		  <li>Gyokuro</li>
		  <li>Matcha</li>
		  <li>Pi Lo Chun</li>
		</ul>
	  </li>
	</ul>
  </li>
</ul>
</li>
</ul> 


<style>

ul, #myUL {
  list-style-type: none;
}

#myUL {
  margin: 0;
  padding: 0;
}
.caret {
  cursor: pointer;
  user-select: none; /* Prevent text selection */
}
.caret::before {
  content: "\25B6";
  color: black;
  display: inline-block;
  margin-right: 6px;
}
.caret-down::before {
  transform: rotate(90deg);
}
.nested {
  display: none;
}
.active {
  display: block;
}
</style>

<script>
var toggler = document.getElementsByClassName("caret");
var i;

for (i = 0; i < toggler.length; i++) {
  toggler[i].addEventListener("click", function() {
	this.parentElement.querySelector(".nested").classList.toggle("active");
	this.classList.toggle("caret-down");
  });
}
</script>`