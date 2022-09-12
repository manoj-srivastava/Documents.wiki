`
<ul id="userguide">
<li><span class="caret"><b>Users' Guide</b></span>
<ul class="nested">
  <li><a href="wiki/TechDocs/.md">KnowHOW Master Data Setup</a></li>
  <li><a href="wiki/TechDocs/.md">Global Configuration</a></li>
  <li><a href="wiki/TechDocs/.md">Project Configuration</a></li>
   <li><a href="wiki/TechDocs/.md">Access Management</a></li>
   <li><a href="wiki/TechDocs/.md">Supported Tools</a></li>
 </ul> 
</li> 
</ul>


<ul id="contGuide">
<li><span class="caret"><b>Contribution Guide</b></span>
<ul class="nested">
  <li><a href="TechDocs/architecture.md">Architecture (logical and Physical)</a></li>
  <li><a href="TechDocs/Architecture.md">Tech Stack</a></li>
   <li><a href="wiki/TechDocs/PhysicalArchitecture.md">Contribution Guidelines</a></li>
   <li><a href="wiki/TechDocs/TechStacks.md">Developer System Setup</a></li>
   <li><a href="wiki/TechDocs/TechStacks.md">Database and Build Setup</a></li>
   <li><a href="wiki/TechDocs/TechStacks.md">Database Collections</a></li>
   <li><a href="wiki/TechDocs/TechStacks.md">Code Quality Acceptance Criteria</a></li>   
   <li><a href="wiki/TechDocs/TechStacks.md">MR Guideline</a></li>
   
   
 </ul> 
</li> 
</ul>



<ul id="devguide">
<li><span class="caret"><b>Developer Guide</b></span>
<ul class="nested">
  <li><a href="TechDocs/architecture.md">Architecture (logical and Physical)</a></li>
  <li><a href="TechDocs/Architecture.md">Tech Stack</a></li>
   <li><a href="wiki/TechDocs/PhysicalArchitecture.md">Contribution Guidelines</a></li>
   <li><a href="wiki/TechDocs/TechStacks.md">Developer System Setup</a></li>
   <li><a href="wiki/TechDocs/TechStacks.md">Database and Build Setup</a></li>
   <li><a href="wiki/TechDocs/TechStacks.md">Database Collections</a></li>
   <li><a href="wiki/TechDocs/TechStacks.md">Code Quality Acceptance Criteria</a></li>   
   <li><a href="wiki/TechDocs/TechStacks.md">MR Guideline</a></li>
   
   
 </ul> 
</li> 
</ul>



<ul id="KPIs">
<li><span class="caret"><b>Scrum KPI</b></span>
<ul class="nested">
   <li><a href="wiki/scrum-kpi/StoryCount.md">Story Count</a></li>
  <li><a href="wiki/scrum-kpi/scrum-AverageResolutiontime.md">Average Resolution Time</a></li>  
  <li><a href="wiki/scrum-kpi/scrum-CodeBuildTime.md">Code Build Time</a></li>  
  <li><a href="wiki/scrum-kpi/scrum-CycleTime.md">Cycle Time</a></li>  
  <li><a href="wiki/scrum-kpi/JiraTechDebt.md">Jira Tech Debt</a></li>
  <li><a href="wiki/scrum-kpi/MeanTimeToMerge.md">Mean Time To Merge</a></li>  
  <li><a href="wiki/scrum-kpi/NumberOfCheckInandMerge.md">Number Of Check In and Merge</a></li>
  <li><a href="wiki/scrum-kpi/SprintCapacity.md">Sprint Capacity</a></li>  
  <li><a href="wiki/scrum-kpi/SprintPredictibility.md">Sprint Predictibility</a></li>  
  <li><a href="wiki/scrum-kpi/SprintVelocity.md">Sprint Velocity</a></li>
  <li><a href="wiki/scrum-kpi/Throughtput.md">Throughtput</a></li>
  
   <li><a href="wiki/scrum-kpi/scrum-dir.md">DIR</a></li>
  <li><a href="wiki/scrum-kpi/scrum-dsr.md">DSR</a></li>   
 <li><a href="wiki/scrum-kpi/FirstTimePassRate.md">First Time Pass Rate</a></li> 
<li><a href="wiki/scrum-kpi/DefectRejectionRate.md">Defect Rejection Rate</a></li>
  <li><a href="wiki/scrum-kpi/DefectRemovalEfficiency.md">Defect Removal Efficiency</a></li>
  
  <li><a href="wiki/scrum-kpi/DefectCountByPriority.md">Defect Count By Priority</a></li>
  
  <li><a href="wiki/scrum-kpi/DefectRCA.md">Defect RCA</a></li>
  <li><a href="wiki/scrum-kpi/CodeQuality.md">Code Quality</a></li>
  <li><a href="wiki/scrum-kpi/SonarVoilations.md">Sonar Voilations</a></li>
  <li><a href="wiki/scrum-kpi/UnitTesting.md">Unit Testing</a></li>
  <li><a href="wiki/scrum-kpi/TestExecutionAndPassPercentage.md">Test Execution And Pass Percentage</a></li>
  <li><a href="wiki/scrum-kpi/SonarTechDebt.md">SonarTechDebt</a></li>
  <li><a href="wiki/scrum-kpi/SprintAutomationCoverage.md">Sprint Automation Coverage</a></li>
  <li><a href="wiki/scrum-kpi/RegressionAutomationCoverage..md">Regression Automation Coverage.</a></li>
  
  <li><a href="wiki/scrum-kpi/ReleaseFrequency.md">Release Frequency</a></li>
  <li><a href="wiki/scrum-kpi/ValueDelivered.md">Value Delivered</a></li>
  
  
</ul>
</li>

<li><span class="caret">**Kanban KPI**</span>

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