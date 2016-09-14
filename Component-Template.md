`Template Code

(function () {
    'use strict';

    angular
        .module('<MODULE_NAME>')
        .component('<COMPONENT_NAME>', {
            bindings: {},
            controller: <COMPONENT_NAME>Controller,
            controllerAs: 'vm',
            templateUrl: 'src/<MODULE>/<TEMPLATE>.html'
        });

    function <COMPONENT_NAME>Controller($scope, errorModalService, mopidyService, reaperService) {
        'ngInject';

        var vm = this;

        var reaper = reaperService.reaper($scope);

        init();

        function setToDefaults() {
            <SET ALL VARIABLES TO NOT CONNECTED DEFAULTS HERE>
        }

        function init() {
            mopidyService.onConnect(onConnect, reaper);
            mopidyService.onDisconnect(onDisconnect, reaper);
            setToDefaults();

            [
            mopidyService.on('<EVENT_NAME>', function (evt) {
               ...
            }, reaper);
            ]
            ...
        }

        function onConnect() {
            mopidyService.rpc('<RPC_FN>', [<ARGS>], reaper)
                .then(function (msg) {
                    ... Do stuff with the data ...
                }).catch(function (err) {
                    if(err.isClientError()) {
                         errorModalService.showError('Error getting current track: ' + err);
                    }
                });
        }

        function onDisconnect() {
            setToDefaults();
        }

    }
})();
`