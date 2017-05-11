<asp:Content ContentPlaceHolderId="PlaceHolderMain" runat="server">
<script src="../SiteAss/JS%20Libraries/jquery.SPServices-2014.02.min.js" type="text/javascript"></script> 
<link href="../../SiteAss/bootstrap-3.3.6-dist/css/bootstrap.min.css" rel="stylesheet">
<link href="../../SiteAss/bootstrap-3.3.6-dist/Custom CSS/Custom.css" rel="stylesheet">
<script type="text/javascript" src="/_layouts/15/1033/strings.js"></script>
<script src="../../SiteAss/jquery-1.11.3.min.js" type="text/javascript"></script>
<script src="../../SiteAss/sppeoplepicker.js" type="text/javascript"></script>
<!--<script type="text/javascript" src="//ajax.googleapis.com/ajax/libs/angularjs/1.5.3/angular.js"></script>
   <script type="text/javascript" src="//ajax.googleapis.com/ajax/libs/angularjs/1.5.3/angular-animate.js"></script>-->
<script language="javascript" type="text/javascript" src="../../SiteAss/AngularJS/angular.min.js"></script>
<script language="javascript" type="text/javascript" src="../../SiteAss/AngularJS/angular-route.js"></script>
<script language="javascript" type="text/javascript" src="../../SiteAss/AngularJS/Controller.js"></script>
<script language="javascript" type="text/javascript" src="../../SiteAss/AngularJS/ServiceCalls.js"></script>
<script language="javascript" type="text/javascript" src="../../SiteAss/AngularJS/Services.js"></script>
<script src="../../SiteAss/bootstrap-3.3.6-dist/js/bootstrap.min.js" type="text/javascript"></script>
<script type="text/javascript" src="../../SiteAss/ui-bootstrap-tpls-1.3.3.js"></script>
<link rel="stylesheet" href="../../SiteAss/bootstrap-3.3.6-dist/Custom CSS/xeditable.min.css">
<script type="text/javascript" language="javascript" type="text/javascript" src="../../SiteAss/AngularJS/xeditable.min.js"></script>
<!------------------------------------- Files for jquery Calender----------------------------------------->
<script src="../../SiteAss/jquery-ui.js" type="text/javascript"></script>
<link rel="stylesheet" href="../../SiteAss/jquery-ui.css">
<script type="text/javascript">
   $(document).ready(function () {
       $("#RibbonContainer").hide();
       $("#sideNavBox").hide();
       $("#customFooter").hide();	 
       $("[data-toggle=tooltip]").tooltip({
   	      // custom positioning
           position: 'center right',
    
           // move tooltip a little bit to the right
           offset: [0, 15],
    
           // there is no delay when the mouse is moved away from the trigger
           delay: 0
       });
     /* $(function() {	     
        $(".Preload").fadeOut(5000, function(){
          $(".content").fadeIn(1000);
        
         });
       
       });	  */ 
       
            
          $("#Ribbon").hide();    // just add this
          $("#s4-ribbonrow").hide();
          $("#customFooter").show();
      });
</script>
<SharePoint:UIVersionedContent UIVersion="4" runat="server">
   <ContentTemplate>
      <div style="padding-left:5px">
   </ContentTemplate>
</SharePoint:UIVersionedContent>
<div class="Preload" style="width:1100px; font-size:10px; margin:0 auto;">
   <img src="../../SiteAssets/spinner.gif" />
</div>
<div ng-app="SkillSetAssesmentApp" ng-controller="ControllerSkillSetAssesment" style="width:1100px; font-size:10px; margin:0 auto;" class="content" >
   <div style="border:1px gray solid; text-align:center; padding:15px; height:75px; width:100%; background-color:green; margin-bottom:5px ">
      <span style="font-size:25px; color:white; ">Skill Set Asseessment</span>
   </div>
   <div style="vertical-align:top; margin-top:10px; width:100%;">
      <table width="100%" cellpadding="4" cellspacing="2" border="1px" >
         <tr>
            <td bgcolor="green" bordercolor="white" colspan="4"><b style="color:white;">Please furnish the below details prior to your assessment</b></td>
         </tr>
         <tr>
            <td data-toggle="tooltip" data-placement="top" title="Tooltip on the top" >Product Line</td>
            <td>
               <select id="masterskill_1_Product_Line" name="CtrlProductLine" class="form-control" ng:class="{true:'has-error', false:''}[!isProductLineValid]" ng-model="ModelSkillSetAssessmentMaster.product_line" ng-options="o as o for o in Product_Line"></select>	
               <span id="lbl_masterskill_1_Product_Line" ng-show="!isProductLineValid"  style="font-size:10px;color:red;">You must specify this field</span>				
            </td>
            <td>Unit</td>
            <td>
               <select id="masterskill_2_Unit" name="CtrlUnit" class="form-control" ng:class="{true:'has-error', false:''}[!isUnitValid]" ng-model="ModelSkillSetAssessmentMaster.unit" ng-options="o as o for o in Unit"></select>
               <span id="lbl_masterskill_2_Unit" ng-show="!isUnitValid" style="font-size:10px;color:red;">You must specify this field</span>
            </td>
         </tr>
         <tr>
            <td>Current Competency</td>
            <td>
               <select id="masterskill_3_Current_Competency" name="CtrlCurrentCompetency" class="form-control" ng:class="{true:'has-error', false:''}[!isCurrentCompetencyValid]" ng-model="ModelSkillSetAssessmentMaster.current_competency" ng-change="ModelSkillSetAssessmentMaster.current_role_in_me_fe_fa = '0'" ng-options="o as o for o in Current_Competency"></select> 
               <span id="lbl_masterskill_3_Current_Competency" ng-show="!isCurrentCompetencyValid" style="font-size:10px;color:red;">You must specify this field</span>
            </td>
            <td>Current Role in ME_FE_FA</td>
            <td>
               <select id="masterskill_4_CurrentRolein_ME_FE_FA" name="CtrlCurrentRoleInME_FE_FA" class="form-control" ng:class="{true:'has-error', false:''}[!isCurrentRoleValid]" ng-model="ModelSkillSetAssessmentMaster.current_role_in_me_fe_fa" ng-change="getTargettedRatingByRole(ModelSkillSetAssessmentMaster.current_role_in_me_fe_fa, ModelSkillSetAssessmentMaster.current_competency)" ng-options="o as o for o in Current_Role_In_ME_FE_FA"></select> 
               <span id="lbl_masterskill_4_CurrentRolein_ME_FE_FA" ng-show="!isCurrentRoleValid" style="font-size:10px;color:red;">You must specify this field</span>
            </td>
         </tr>
         <tr>
            <td>Total Manufacturing Work Experience (Non-Deere+Deere)</td>
            <td>
               <select id="masterskill_5_toalWorkExperience" name="CtrlTotalManufacturingWorkExperience" class="form-control" ng:class="{true:'has-error', false:''}[!isTotalWorkExperienceValid]" ng-model="ModelSkillSetAssessmentMaster.total_manufacturing_work_experience" ng-options="o as o for o in Total_Manufacturing_Work_Experience"></select>
               <span id="lbl_masterskill_5_toalWorkExperience" ng-show="!isTotalWorkExperienceValid" style="font-size:10px;color:red;">You must specify this field</span>
            </td>
            <td>Experience in Present Position</td>
            <td>
               <select id="masterskill_6_ExperienceinPresentPosition" name="CtrlExperienceinPresentPosition" class="form-control" ng:class="{true:'has-error', false:''}[!isExperienceInCurrentPositionValid]" ng-model="ModelSkillSetAssessmentMaster.experience_in_present_position" ng-options="o as o for o in Experience_In_Present_Position"></select>
               <span id="lbl_masterskill_6_ExperienceinPresentPosition" ng-show="!isExperienceInCurrentPositionValid" style="font-size:10px;color:red;">You must specify this field</span>
            </td>
         </tr>
         <tr>
            <td>Experience in ME Function</td>
            <td>
               <select id="masterskill_7_Experiencein_ME" name="CtrlExperienceinMEFunction" class="form-control" ng:class="{true:'has-error', false:''}[!isExperienceInMeFunctionValid]" ng-model="ModelSkillSetAssessmentMaster.experience_in_me_function" ng-options="o as o for o in Experience_In_ME_Function"></select> 
               <span id="lbl_masterskill_7_Experiencein_ME" ng-show="!isExperienceInMeFunctionValid" style="font-size:10px;color:red;">You must specify this field</span>
            </td>
            <td>Are you aware of the ME SharePoint site and how to get there ?</td>
            <td>
               <select id="masterskill_8_Awareof_ME" class="form-control" ng:class="{true:'has-error', false:''}[!isAwareOfMeSharepointSiteValid]" ng-model="ModelSkillSetAssessmentMaster.are_you_aware_of_the_me_sharepoint_site" ng-options="o as o for o in Are_You_Aware_Of_The_ME_SharePoint_Site"></select>
               <span id="lbl_masterskill_8_Awareof_ME" ng-show="!isAwareOfMeSharepointSiteValid" style="font-size:10px;color:red;">You must specify this field</span>
            </td>
         </tr>
         <tr>
            <td>Process Area you work in</td>
            <td>
               <select id="masterskill_9_ProcessArea" class="form-control" ng:class="{true:'has-error', false:''}[!isProcessAreaYouWorkInValid]" ng-model="ModelSkillSetAssessmentMaster.process_area_you_work_in" ng-options="o as o for o in Process_Area_You_Work_In"></select>
               <span id="lbl_masterskill_9_ProcessArea" ng-show="!isProcessAreaYouWorkInValid" style="font-size:10px;color:red;">You must specify this field</span>
            </td>
            <td>Manufacturing Engineering Development Program Status</td>
            <td>
               <select id="masterskill_10_ME_DevelopmentProgramStatus" class="form-control" ng:class="{true:'has-error', false:''}[!isMeDevelopmentProgramStatusValid]" ng-model="ModelSkillSetAssessmentMaster.manufacturing_engineering_development_program_status" ng-options="o as o for o in Manufacturing_Engineering_Development_Program_Status"></select>
               <span id="lbl_masterskill_10_ME_DevelopmentProgramStatus" ng-show="!isMeDevelopmentProgramStatusValid" style="font-size:10px;color:red;">You must specify this field</span>
            </td>
         </tr>
         <tr>
            <td>Employment Status</td>
            <td>
               <select id="masterskill_11_EmploymentStatus" class="form-control" ng:class="{true:'has-error', false:''}[!isEmploymentStatusValid]" ng-model="ModelSkillSetAssessmentMaster.employment_status" ng-options="o as o for o in Employment_Status"></select>
               <span id="lbl_masterskill_11_EmploymentStatus" ng-show="!isEmploymentStatusValid" style="font-size:10px;color:red;">You must specify this field</span>
            </td>
            <td >Which sub-domain under Manufacturing do you belong to ?</td>
            <td colspan="2" >
               <select id="skill_12_Employee_Rating" class="form-control" ng:class="{true:'has-error', false:''}[!isSubDomainUnderManufacturingYouBelongToValid]" ng-model="ModelSkillSetAssessmentMaster.sub_domain_under_manufacturing_you_belong_to" ng-change="setEmployeeRatingModelEmpty(ModelSkillSetAssessmentMaster, ModelEmployeeRating)" ng-options="o as o for o in Sub_Domain_Under_Manufacturing_You_Belong_To"></select>
               <span id="lblskill_12_Employee_Rating" ng-show="!isSubDomainUnderManufacturingYouBelongToValid" style="font-size:10px;color:red;">You must specify this field</span>
            </td>
         </tr>
      </table>
   </div>
   <div id="buttonDiv" style="vertical-align:top; min-height:40px; width:100%; margin-top:10px">
      <table width="100%" cellpadding="4" cellspacing="2" border="1px" >
      <tr>
         <td align="center" colspan="4"> 
            <button id="btnsubmit" type="button" class="btn btn-primary" ng-click="addItem(ModelSkillSetAssessmentMaster, ModelEmployeeRating, ModelEmployeeComments)">Submit</button>
            <button id="btncancel" ng-click="redirectToListDisplayPage()" type="button" class="btn btn-primary">Cancel</button>
         </td>
      </tr>
   </div>
</div>