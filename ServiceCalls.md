(function() {
    angular.module("SkillSetAssesmentApp")
        .factory("serviceCalls", ["baseSvc", function(baseService) {
            var listEndPoint = '/_api/web/';

            var getAll = function() {
                var query = listEndPoint + "lists/GetByTitle('Project')/Items";
                return baseService.getRequest(query);
            };

            var getChoiseOptionsFromList = function(fieldName) {
                var query = listEndPoint + "lists/GetByTitle('Skill Set Assessment Master')/fields?$filter=title eq '" + fieldName + "'";
                return baseService.getRequest(query);
            };

            var getLoggedInUserDetails = function() {
                var query = "/_api/SP.UserProfiles.PeopleManager/GetMyProperties";
                return baseService.getRequest(query);
            };

            var getPersonID = function(RacfId) {
                var query = listEndPoint + "siteusers(@v)?@v='" + encodeURIComponent(RacfId) + "'";
                return baseService.getRequest(query);
            };


            var addNewEmployeeTargetedRating = function(ModelEmployeeTargetedRating) {
                var data = {
                    __metadata: {
                        'type': 'SP.Data.Skill_x0020_Set_x0020_Assessment_x0020__x0020_Employee_x0020_Targeted_x0020_RatingListItem'
                    },
                    Title: ModelEmployeeTargetedRating.racf_Id,
                    High_x0020_Level_x0020_Manufactu: ModelEmployeeTargetedRating.high_level_manufacturing_planning,
                    Manufacturing_x0020_Design_x0020: ModelEmployeeTargetedRating.manufacturing_design_process,


                };

                var url = listEndPoint + "lists/GetByTitle('Skill Set Assessment - Employee Targeted Rating')/Items";
                return baseService.postRequest(data, url);
            };


            var updateEmployeeTargetedRating = function(ModelEmployeeTargetedRating, spListItemID) {
                var data = {
                    __metadata: {
                        'type': 'SP.Data.Skill_x0020_Set_x0020_Assessment_x0020__x0020_Employee_x0020_Targeted_x0020_RatingListItem'
                    },
                    Title: ModelEmployeeTargetedRating.racf_Id,
                    High_x0020_Level_x0020_Manufactu: ModelEmployeeTargetedRating.high_level_manufacturing_planning,
                    Manufacturing_x0020_Design_x0020: ModelEmployeeTargetedRating.manufacturing_design_process,


                };

                var url = listEndPoint + "lists/GetByTitle('Skill Set Assessment - Employee Targeted Rating')/GetItemById(" + spListItemID + ")";
                return baseService.updateRequest(data, url);
            };



            return {
                getAll: getAll,
                getChoiseOptionsFromList: getChoiseOptionsFromList
            };



        }]);
})();