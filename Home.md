$(function() {
    $(".Preload").fadeOut(5000, function() {
        $(".content").fadeIn(1000);

    });

});
angular.module('SkillSetAssesmentApp', ['ui.bootstrap', 'xeditable']);

angular.module('SkillSetAssesmentApp').run(function(editableOptions) {
    editableOptions.theme = 'bs3'; // bootstrap3 theme. Can be also 'bs2', 'default'
});
angular.module('SkillSetAssesmentApp').controller('ControllerSkillSetAssesment', ['$scope', '$filter', '$timeout', 'serviceCalls',
    function($scope, $filter, $timeout, serviceCalls) {

        var initializeVar = function() {
            $scope.isProductLineValid = true;
            $scope.isUnitValid = true;
            $scope.isCurrentCompetencyValid = true;
            $scope.isCurrentRoleValid = true;
        }

        $scope.addItem = function(ModelSkillSetAssessmentMaster, ModelEmployeeRating, ModelEmployeeComments) {
            errorCount = 0;

            if ($scope.validateSkillSetAssessmentMaster(ModelSkillSetAssessmentMaster, ModelEmployeeRating, ModelEmployeeComments)) {

                /* if($("#validateCheckbox input:checkbox:checked").length > 0)
		            {
		               //errorCount += 1;
		               return true;
		            }
		            else
		            {
		              alert("Please check atleast one Competency");
		              return false;
		            } */
                //-------------- get the LoggedInUser Details --------//
                serviceCalls.getLoggedInUserDetails().then(function(response1) {

                    //-------------- check if the record already exists --------//
                    serviceCalls.checkIfAlreadyExistsNew(response1.d.AccountName).then(function(response2) {

                        if (response2.d.results.length == 0) {
                            //-------------- setting the racfID for both models to be submitted --------//
                            ModelSkillSetAssessmentMaster.racf_Id = response1.d.AccountName;
                            ModelEmployeeRating.racf_Id = response1.d.AccountName;
                            ModelEmployeeComments.racf_Id = response1.d.AccountName;

                            var managerRacfId = 'i:0#.w|' + response1.d.ExtendedManagers.results[response1.d.ExtendedManagers.results.length - 1];
                            var employeeRacfId = 'i:0#.w|' + response1.d.AccountName;

                            //-------------- get Manager person ID --------//
                            serviceCalls.getPersonID(managerRacfId).then(function(response3) {
                                //-------------- get Employee person ID --------//
                                serviceCalls.getPersonID(employeeRacfId).then(function(response4) {

                                    if (response3.d.Id != "" && response4.d.Id != "") {
                                        ModelSkillSetAssessmentMaster.manager_Id = response3.d.Id;
                                        ModelSkillSetAssessmentMaster.employee_Id = response4.d.Id;

                                        //-------------- insert in Skil Set Assessment Master list --------//
                                        serviceCalls.addNewSkillAssessment(ModelSkillSetAssessmentMaster).then(function(response5) {

                                            if (response5.d.ID != "") {
                                                //-------------- insert in Employee Rating list --------//
                                                serviceCalls.addNewEmployeeRating(ModelEmployeeRating).then(function(response6) {
                                                    if (response6.d.ID != "") {
                                                        serviceCalls.addNewEmployeeComments(ModelEmployeeComments).then(function(response7) {
                                                            if (response7.d.ID != "") {
                                                                alert("Record submitted successfully");
                                                                $timeout($scope.redirectToListDisplayPage(), 3000);
                                                            }
                                                        })
                                                    }
                                                })
                                            }
                                        })
                                    }
                                })
                            })
                        } else {
                            alert('Record already exists !');
                            $timeout($scope.redirectToListDisplayPage(), 3000);
                        }
                    })
                })
            }
        }

        $scope.redirectToListDisplayPage = function() {
            window.location.href = _spPageContextInfo.webAbsoluteUrl + "/Lists/Skill Assessment Master/AllItems.aspx";
        }
        $scope.validateSkillSetAssessmentMaster = function(ModelSkillSetAssessmentMaster, ModelEmployeeRating, ModelEmployeeComments) {


            /*---------------------------------------------------- Master fields validation---------------------------------------------------*/
            if (angular.isUndefined(ModelSkillSetAssessmentMaster.product_line)) {
                $scope.isProductLineValid = false;
                errorCount += 1;
            } else {
                $scope.isProductLineValid = true;
            }
        }

        $scope.getTargettedRatingByRole = function(Role, Competency) {

            serviceCalls.getTargetRatingDetailsByRoleNew(Role, Competency).then(function(response) {
                if (response.d.results.length != 0) {
                    $scope.tempVar.high_level_manufacturing_planning = response.d.results[0].High_x0020_Level_x0020_Manufactu;
                    $scope.tempVar.manufacturing_design_process = response.d.results[0].Manufacturing_x0020_Design_x0020;
                    $scope.tempVar.product_model_review = response.d.results[0].Product_x0020_Model_x0020_Review;
                }
            })
        }

        serviceCalls.getChoiseOptionsFromList('Product Line').then(function(response) {
            $scope.Product_Line = response.d.results[0].Choices.results;
        });

        serviceCalls.getChoiseOptionsFromList('Unit').then(function(response) {
            $scope.Unit = response.d.results[0].Choices.results;
        });

        $scope.tempVar = {
            high_level_manufacturing_planning: "",
            manufacturing_design_process: "",
            product_model_review: ""
        };



    }
])