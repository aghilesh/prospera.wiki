/**
 * @@Author : Sreekanth PS
 * @@Version : 0.0.1.0
 * @@CreatedDate : 28 Jan 2014
 * @@Description : Service entity definitions for each request & response types. Object of this entity is sent to the network layer for the request. The network layer populates the response into the response entities defined in the namespace. The data is contained in the model object.
 * @@ChangeLog : {{version, developer name and changes on the file}}
 * 	
 * (c) 2014 Tata Consultancy Services Limited.  All Rights Reserved.
 **/


def.data.service_entities = def.data.com_entities || {};

/**
 * 
 * BaseInterface for service entities
 */
def.data.service_entities.BaseInterface = {
}

/**
 * Base service entity implements the global base class with the behaviour defined in the base interface.
 * @type @exp;def@pro;data@pro;Base@call;inheritWith
 */
def.data.service_entities.Base = def.data.Base.inheritWith(function(base, baseCtor) {
    return{
        constructor: function(valueMap) {
            var _this = this;
            baseCtor && baseCtor.call(this);
            
            this.payload = (new def.data.entities.MessagePayload()).cast(props.config.messageEnvelope.payload);
            this.properties.payloadVersion = "0.1";
            this.properties.payloadType = "Base";

        },
        getPayload: function(){
            return this.payload;
        },
        getDataEntity: function(){
            var i,identifier, dataEntity={};
            for(i = 0; i < this.payload.dataEntity.length; i++){
                identifier = this.getEntityIdentifier(this.payload.dataEntity[i].getVersion());
                if(dataEntity.hasOwnProperty(identifier) && !Array.isArray(dataEntity[identifier])){                  
                    dataEntity[identifier] = new Array(dataEntity[identifier]); 
                    dataEntity[identifier].push(this.payload.dataEntity[i]);
                }else if(dataEntity.hasOwnProperty(identifier) && Array.isArray(dataEntity[identifier])){
                    dataEntity[identifier].push(this.payload.dataEntity[i]);  
                }else{
                    dataEntity[identifier] = this.payload.dataEntity[i];
                }
            }
            return dataEntity;
        },
        createDataEntity: function(serviceConfig, isResponse) {
            var _this = this, i;
            if (serviceConfig.length <= 0) {
                return;
            }
            var _version = (isResponse)? props.config.entity.generalKey.version : 'version';
            _this.payload.dataEntity = [];
 
            for (i = 0; i < serviceConfig.length; i++) {
                _this.payload.dataEntity.push(_this.cast.call(_this, serviceConfig[i], _version, isResponse));
            }
        },
        cast: function(serviceConfig, version, isResponse) {
            var _this = this;
            return (new def.data.entities[_this.getEntity(serviceConfig[version])])
                    .cast(serviceConfig, isResponse);
        },
        excerpt: function(){
            var _this = this;
            var dataArray = [];
            Object.keys(_this.entity).forEach(function(key){
                dataArray.push(_this.entity[key].properties.entity);
            })
            this.entity = dataArray;
        },
        setOperation: function(operation) {
            this.payload.operation = operation;
        },
        setCategory: function(category) {
            this.payload.category = category;
        },
        setDataEntity: function(dataEntity){
            var _this = this;
            var dataArray = [];
            Object.keys(dataEntity).forEach(function(key){
                dataArray.push(dataEntity[key].properties.entity);
            });
            this.payload.dataEntity = dataArray;
        },
        getEntityName: function(version) {
            var _ver = version.split(props.config.entity.versionSeperator);
            return _ver[0];
        }
    }
}, def.data.service_entities.BaseInterface);



//
///**
// * 
// * Login request class.
// */
//def.data.service_entities.Login = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//            var _this = this;
//            this.username = '';
//            this.password = '';             //payload version
//
//            $.extend(this.properties, {
//                "payloadVersion": "0.1",
//                "payloadType": function() {
//                    return "Login";
//                }
//            });
//
//            //payload type to be sent as a header in the data call.
//            //End point key - the key has a mapping in the config file. The actual endpoint to which the request should be directed is mentioned in the config mapping.
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        },
//    }
//});
//
//
///**
// * 
// * Login response class
// */
//def.data.service_entities.LoginResponse = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//            $.extend(this.properties, {
//                "payloadVersion": "0.1",
//                "payloadType": "LoginResponse"
//            });
//            this.loginStatus = "";
//            this.login = new def.data.entities.Login();
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        },
//    }
//});
//
///**
// * 
// * Logout request class.
// */
//def.data.service_entities.Logout = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//            $.extend(this.properties, {
//                "payloadVersion": "0.1",
//                "payloadType": "Logout"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        },
//    }
//});
//
//
///**
// * 
// * Logout response class
// */
//def.data.service_entities.LogoutResponse = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//            $.extend(this.properties, {
//                "payloadVersion": "0.1",
//                "payloadType": "LogoutResponse"
//            });
//            this.status = "";
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        },
//    }
//});
//
///**
// * 
// * CustomerInfo request
// */
//def.data.service_entities.CustomerInfo = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            var _this = this;
//            baseCtor.call(this);
//            this.category = '';
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': function() {
//                    return "CustomerInfo" + _this.category;
//                }
//            });
//
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        },
//    }
//});
//
///**
// * 
// * CustomerInfo response object.
// */
//def.data.service_entities.CustomerInfoResponse = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//
//            this.personalDetails = new def.data.entities.PersonalDetails();
//            this.contactDetails = new def.data.entities.ContactDetails();
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "CustomerInfoResponse"
//            });
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        },
//    }
//});
//
///**
// * 
// * Accounts request class
// */
//def.data.service_entities.Accounts = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "Accounts"
//            });
//            this.category = "";
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        },
//    }
//});
//
//def.data.service_entities.AccountListResponse = def.data.entities.AccountList.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "AccountListResponse"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    }
//}, def.data.service_entities.BaseInterface);
//
///**
// * 
// * Beneficiary List request class
// */
//def.data.service_entities.BeneficiaryList = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//
//            this.category = "";
//            this.filter = "min";
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "BeneficiaryList"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        },
//    }
//});
//
///**
// * 
// * Beneficiary List response class
// */
//def.data.service_entities.BeneficiaryListResponse = def.data.entities.BeneficiaryList.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "BeneficiaryListResponse"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    }
//}, def.data.service_entities.BaseInterface);
//
///**
// * 
// * Add Beneficiary
// */
//def.data.service_entities.AddBeneficiaryConfirm = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "AddBeneficiaryConfirm"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        },
//    }
//});
//
///**
// * 
// * Add Beneficiary response class
// */
//def.data.service_entities.AddBeneficiaryConfirmResponse = def.data.entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "AddBeneficiaryConfirmResponse"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    }
//});
//
///**
// * 
// * Add Beneficiary Submit
// */
//def.data.service_entities.AddBeneficiarySubmit = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "AddBeneficiarySubmit"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        },
//    }
//});
//
///**
// * 
// * Add Beneficiary Submit response class
// */
//def.data.service_entities.AddBeneficiarySubmitResponse = def.data.entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "AddBeneficiarySubmitResponse"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    }
//});
//
///**
// * 
// * Bills List request class
// */
//def.data.service_entities.Bills = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "BillsRequest"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        },
//    }
//});
//
///**
// * 
// * Bills List response class
// */
//def.data.service_entities.BillsListResponse = def.data.entities.BillsList.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "BillsListResponse"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    }
//}, def.data.service_entities.BaseInterface);
//
///**
// * 
// * Future Transactions request class
// */
//def.data.service_entities.FutureTransactions = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            var _this = this;
//            baseCtor.call(this);
//
//            this.month = '';
//            this.year = '';
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': function() {
//                    return "FutureTransactionsRequest";//-" + _this.query;
//                }
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        },
//    }
//});
//
////NEW
//def.data.service_entities.FutureTransactionsAll = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            var _this = this;
//            baseCtor.call(this);
//
//            this.month = '';
//            this.year = '';
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': function() {
//                    return "FutureTransactionsRequestAll";//-" + _this.query;
//                }
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        },
//    }
//});
//
///**
// * 
// * Future Transactions response class
// */
//def.data.service_entities.FutureTransactionsResponse = def.data.entities.FutureTransactionList.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "FutureTransactionsResponse"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    }
//}, def.data.service_entities.BaseInterface);
//
///**
// * 
// * Term Deposits request class
// */
//def.data.service_entities.MaturingTermDeposits = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "MaturingTermDeposits"
//            });
//            this.category = def.data.enums.AccountType.TERM.value;
//            this.filter = "";
//            this.accNumber = "";
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
//
//def.data.service_entities.MaturingTermDepositsResponse = def.data.entities.AccountList.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "MaturingTermDepositsResponse"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//}, def.data.service_entities.BaseInterface);
//
///**
// * 
// * Account Details request class
// */
//def.data.service_entities.AccountDetails = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            var _this = this;
//            baseCtor.call(this);
//
//            this.category = "";
//            this.filter = "max";
//            this.accNumber = "";
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': function() {
//                    return "AccountDetails"; //-" + _this.accNumber;
//
//                }
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
//
///**
// * 
// * Account Details response class
// */
//def.data.service_entities.AccountDetailsResponse = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "AccountDetailsResponse"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
//
///**
// * 
// * Beneficiary Details request class
// */
//def.data.service_entities.BeneficiaryDetails = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            var _this = this;
//            baseCtor.call(this);
//
//            this.id = "";
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': function() {
//                    return "BeneficiaryDetails";//-" + _this.id;
//                }
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
//
///**
// * 
// * Beneficiary Details Response class
// */
//def.data.service_entities.BeneficiaryDetailsResponse = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "BeneficiaryDetailsResponse"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
//
///**
// * 
// * Transactions request class
// */
//def.data.service_entities.Transactions = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            var _this = this;
//            baseCtor.call(this);
//
//            this.accNumber = "";
//            this.maxLimit = "";
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': function() {
//                    return "transactions";// -" + _this.accNumber;
//                }
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
//
///**
// * 
// * Transactions response class
// */
//def.data.service_entities.TransactionsResponse = def.data.entities.TransactionList.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "TransactionsResponse"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//}, def.data.service_entities.BaseInterface);
//
///**
// * 
// * Funds Transfer Proceed request class.
// */
//def.data.service_entities.FundsTransferProceed = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            var _this = this;
//            baseCtor.call(this);
//            
//            this.fromAccountNumber = "";
//            this.toAccountNumber = "";
//            this.date = "";
//            this.amount = "";
//            this.remarks = "";
//            this.currency = "";
//            this.transferType = "";
//            this.frequency = "";
//            this.stopTransferType = "";
//            this.dateToStartTransfer = "";
//            this.dateToStopTransfer = "";
//            this.noOfTransfers = "";
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "FundsTransferProceed"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
//
///**
// * 
// * Funds Transfer Proceed response class
// */
//def.data.service_entities.FundsTransferProceedResponse = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//            
//            this.fromAccountNumber = "";
//            this.toAccountNumber = "";
//            this.date = "";
//            this.amount = "";
//            this.remarks = "";
//            this.currency = "";
//            this.transferType = "";
//            this.frequency = "";
//            this.stopTransferType = "";
//            this.dateToStartTransfer = "";
//            this.dateToStopTransfer = "";
//            this.noOfTransfers = "";
//            this.txnPassword = "";
//        
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "FundsTransferProceedResponse"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
//
///**
// * 
// * Funds Transfer Submit request class.
// */
//def.data.service_entities.FundsTransferSubmit = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            var _this = this;
//            baseCtor.call(this);
//
//            this.fromAccountNumber = "";
//            this.toAccountNumber = "";
//            this.date = "";
//            this.amount = "";
//            this.remarks = "";
//            this.currency = "";
//            this.transferType = "";
//            this.frequency = "";
//            this.stopTransferType = "";
//            this.dateToStopTransfer = "";
//            this.noOfTransfers = "";
//            this.txnPassword = "";
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "FundsTransferSubmitRequest"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
//
///**
// * 
// * Funds Transfer Submit response class
// */
//def.data.service_entities.FundsTransferSubmitResponse = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "FundsTransferSubmitResponse"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
//
///**
// * 
// * Delete Beneficiary Submit request class.
// */
//def.data.service_entities.DeleteBeneficiarySubmit = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            var _this = this;
//            baseCtor.call(this);
//
//            this.name = "";
//            this.number = "";
//            this.confirmNumber = "";
//            this.routingTransitNumber = "";
//            this.bankName = "";
//            this.branchName = "";
//            this.limit = "";
//            this.type = "";
//            this.txnPassword = "";
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "DeleteBeneficiarySubmit"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
//
///**
// * 
// * Delete Beneficiary Submit Response class
// */
//def.data.service_entities.DeleteBeneficiarySubmitResponse = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "DeleteBeneficiarySubmitResponse"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
//
///**
// * 
// * Delete Future Transaction Submit request class.
// */
//def.data.service_entities.DeleteFutureTransactionSubmit = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            var _this = this;
//            baseCtor.call(this);
//
//            this.id = "";
//            this.txnPassword = "";
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "DeleteFutureTransactionSubmit"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
//
///**
// * 
// * Delete Future Transaction Submit Response class
// */
//def.data.service_entities.DeleteFutureTransactionSubmitResponse = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "DeleteFutureTransactionSubmitResponse"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
//
///**
// * 
// * Search Routing Number request class
// */
//def.data.service_entities.SearchRoutingNumber = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            var _this = this;
//            baseCtor.call(this);
//
//            this.routingTransitNumber = "";
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': function() {
//                    return "SearchRoutingNumber";//-" + _this.routingTransitNumber;
//                }
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
//
///**
// * 
// * Search Routing Number Response class
// */
//def.data.service_entities.SearchRoutingNumberResponse = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "SearchRoutingNumberResponse"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
//
//
///**
// * 
// * Locations List request class
// */
//def.data.service_entities.Locations = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "LocationsRequest"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        },
//    }
//});
//
///**
// * 
// * Locations List response class
// */
//def.data.service_entities.LocationsListResponse = def.data.entities.LocationsList.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "LocationsListResponse"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    }
//}, def.data.service_entities.BaseInterface);
//
//
///**
// * 
// * Categories List request class
// */
//def.data.service_entities.BillerCategories = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//
//            this.locationId = "";
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "BillerCategoriesRequest"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        },
//    }
//});
//
///**
// * 
// * Categories List response class
// */
//def.data.service_entities.BillerCategoriesListResponse = def.data.entities.BillerCategoriesList.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "BillerCategoriesListResponse"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    }
//}, def.data.service_entities.BaseInterface);
//
///**
// * 
// * Sub Categories List request class
// */
//def.data.service_entities.BillerSubCategories = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//
//            this.locationId = "";
//            this.categoryId = "";
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "BillerSubCategoriesRequest"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        },
//    }
//});
//
///**
// * 
// * Sub Categories List response class
// */
//def.data.service_entities.BillerSubCategoriesListResponse = def.data.entities.BillerSubCategoriesList.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "BillerSubCategoriesListResponse"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    }
//}, def.data.service_entities.BaseInterface);
//
///**
// * 
// * Billers List request class
// */
//def.data.service_entities.Billers = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//
//            this.location = {};
//            this.category = {};
//            this.subCategory = {};
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "BillersRequest"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        },
//    }
//});
///**
// * 
// * Billers List request class
// */
//def.data.service_entities.customerBillers = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//
//            this.location = {};
//            this.category = {};
//            this.subCategory = {};
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "CustomerBillersRequest"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        },
//    }
//});
//
///**
// * 
// * Billers List response class
// */
//def.data.service_entities.BillersListResponse = def.data.entities.BillersList.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "BillersListResponse"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    }
//}, def.data.service_entities.BaseInterface);
//
//
///**
// * 
// * Bill Payment Proceed request class.
// */
//def.data.service_entities.BillPaymentProceed = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            var _this = this;
//            baseCtor.call(this);
//
//            this.billerId = "";
//            this.billRefNo = "";
//            this.amount = "";
//            this.currency = "";
//            this.accNo = "";
//            this.scheduledDate = "";
//            this.paymentOption = "";
//            this.repeatOption = "";
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "BillPaymentProceedRequest"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
//
///**
// * 
// * Bill Payment Proceed response class
// */
//def.data.service_entities.BillPaymentProceedResponse = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "BillPaymentProceedResponse"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
//
///**
// * 
// * Bill Payment Proceed request class.
// */
//def.data.service_entities.BillPaymentSubmit = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            var _this = this;
//            baseCtor.call(this);
//
//            this.billerId = "";
//            this.billRefNo = "";
//            this.amount = "";
//            this.currency = "";
//            this.accNo = "";
//            this.scheduledDate = "";
//            this.paymentOption = "";
//            this.repeatOption = "";
//            this.txnPassword = "";
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "BillPaymentSubmitRequest"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
//
///**
// * 
// * Funds Transfer Proceed response class
// */
//def.data.service_entities.BillPaymentSubmitResponse = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "BillPaymentSubmitResponse"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
//
///**
// * 
// * Manage Biller Proceed request class.
// */
//def.data.service_entities.ManageBillerProceed = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            var _this = this;
//            baseCtor.call(this);
//
//            this.locationId = "";
//            this.categoryId = "";
//            this.subCategoryId = "";
//            this.billerId = "";
//            this.billerName = "";
//            this.billRefNo = "";
//            this.paymentOption = "";
//            this.repeatOption = "";
//            this.fromAccount = "";
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "ManageBillerProceedRequest"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
//
///**
// * 
// * Manage Biller Proceed Response class
// */
//def.data.service_entities.ManageBillerProceedResponse = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "ManageBillerProceedResponse"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
//
///**
// * 
// * Manage Biller Submit request class.
// */
//def.data.service_entities.ManageBillerSubmit = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            var _this = this;
//            baseCtor.call(this);
//
//            this.locationId = "";
//            this.categoryId = "";
//            this.subCategoryId = "";
//            this.billerId = "";
//            this.billerName = "";
//            this.billRefNo = "";
//            this.paymentOption = "";
//            this.repeatOption = "";
//            this.fromAccount = "";
//            this.txnPassword = "";
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "ManageBillerSubmitRequest"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
//
///**
// * 
// * Manage Biller Submit Response class
// */
//def.data.service_entities.ManageBillerSubmitResponse = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "ManageBillerSubmitResponse"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
//
//
///**
// * 
// * Delete Biller Submit request class.
// */
//def.data.service_entities.DeleteBillerSubmit = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//
//            baseCtor.call(this);
//
//            this.billerId = "";
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "DeleteBillerSubmitRequest"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
//
///**
// * 
// * Delete Biller Submit Response class
// */
//def.data.service_entities.DeleteBillerSubmitResponse = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "DeleteBillerSubmitResponse"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
//
///**
// * 
// * Delete Bill Submit request class.
// */
//def.data.service_entities.DeleteBillSubmit = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//
//            baseCtor.call(this);
//
//            this.billerId = "";
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "DeleteBillSubmitRequest"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
//
///**
// * 
// * Delete Biller Submit Response class
// */
//def.data.service_entities.DeleteBillSubmitResponse = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "DeleteBillSubmitResponse"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
//
//
///**
// * 
// * Cards List request class
// */
//def.data.service_entities.Cards = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "Cards"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        },
//    }
//});
//
///**
// * 
// * Cards List response class
// */
//def.data.service_entities.CardsListResponse = def.data.entities.CardsList.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "CardsListResponse"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    }
//}, def.data.service_entities.BaseInterface);
//
//
///**
// * 
// * Bill Payment Proceed request class.
// */
//def.data.service_entities.CardPaymentProceed = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            var _this = this;
//            baseCtor.call(this);
//
//            this.cardId = "";
//            this.accNo = "";
//            this.amount = "";
//            this.transferType = "";
//            this.scheduledDate = "";
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "CardPaymentProceed"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
//
///**
// * 
// * Bill Payment Proceed response class
// */
//def.data.service_entities.CardPaymentProceedResponse = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "CardPaymentProceedResponse"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
//
///**
// * 
// * Bill Payment Proceed request class.
// */
//def.data.service_entities.CardPaymentSubmit = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            var _this = this;
//            baseCtor.call(this);
//
//            this.cardId = "";
//            this.accNo = "";
//            this.amount = "";
//            this.transferType = "";
//            this.scheduledDate = "";
//            this.txnPassword = "";
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "CardPaymentSubmit"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
//
///**
// * 
// * Funds Transfer Proceed response class
// */
//def.data.service_entities.CardPaymentSubmitResponse = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "CardPaymentSubmitResponse"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
//
///**
// * 
// * Transactions request class
// */
//def.data.service_entities.CardTransactions = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            var _this = this;
//            baseCtor.call(this);
//
//            this.cardNumber = "";
//            this.maxLimit = "";
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': function() {
//                    return "cardTransactions";//-" + _this.cardNumber;
//                }
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
//
///**
// * 
// * Transactions response class
// */
//def.data.service_entities.CardTransactionsResponse = def.data.entities.TransactionList.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "CardTransactionsResponse"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//}, def.data.service_entities.BaseInterface);
//
///**
// * 
// * Transactions request class
// */
//def.data.service_entities.CardStatement = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            var _this = this;
//            baseCtor.call(this);
//
//            this.cardNumber = "";
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': function() {
//                    if (_this.cardNumber) {
//                        return "statement";//-" + _this.cardNumber;
//                    }
//                    else
//                    {
//                        return "statement"
//                    }
//
//                }
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
//
///**
// * 
// * Transactions response class
// */
//def.data.service_entities.CardStatementResponse = def.data.entities.CardStatement.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "CardStatementResponse"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//}, def.data.service_entities.BaseInterface);
//
//
//
///**
// * CardSummary request class
// */
//def.data.service_entities.AccountSummary = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            var _this = this;
//            baseCtor.call(this);
//
//            this.cardNumber = "";
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': function() {
//                    return "summary";//-" + _this.cardNumber;
//                }
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
//
///**
// * 
// * CardSummary response class
// */
//def.data.service_entities.AccountSummaryResponse = def.data.entities.AccountSummary.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "AccountSummaryResponse"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//}, def.data.service_entities.BaseInterface);
//
//
//
///**
// * Payment History request class
// */
//def.data.service_entities.PaymentHistory = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            var _this = this;
//            baseCtor.call(this);
//
//            this.cardNumber = "";
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': function() {
//                    return "paymentHistory";//-" + _this.cardNumber;
//                }
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
//
///**
// * 
// * CardSummary response class
// */
//def.data.service_entities.PaymentHistoryResponse = def.data.entities.PaymentHistory.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "PaymentHistoryResponse"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//}, def.data.service_entities.BaseInterface);
//
//
///**
// * 
// * Bills List request class
// */
//def.data.service_entities.Offers = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "Offers"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        },
//    }
//});
//
///**
// * 
// * Bills List response class
// */
//def.data.service_entities.OffersListResponse = def.data.entities.OffersList.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "OffersListResponse"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    }
//}, def.data.service_entities.BaseInterface);
///**
// * Reward Point request class
// */
//def.data.service_entities.RewardPoint = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            var _this = this;
//            baseCtor.call(this);
//
//            this.cardNumber = "";
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': function() {
//                    return "rewardPoint";//-" + _this.cardNumber;
//                }
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
//
///**
// * 
// * Reward Point response class
// */
//def.data.service_entities.RewardPointResponse = def.data.entities.PaymentHistory.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "RewardPointResponse"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
//
///**
// * 
// * Close account Proceed request class.
// */
//def.data.service_entities.CloseAccountProceed = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            var _this = this;
//            baseCtor.call(this);
//
//            this.amount = "";
//            this.toAccount = "";
//            this.fromAccount = "";
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "CloseAccountProceedRequest"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
//
///**
// * 
// * Close accountt Proceed response class.
// */
//def.data.service_entities.CloseAccountProceedResponse = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            var _this = this;
//            baseCtor.call(this);
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "CloseAccountProceedResponse"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
//
///**
// * 
// * Close account submit request class.
// */
//def.data.service_entities.CloseAccountSubmit = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            var _this = this;
//            baseCtor.call(this);
//
//            this.amount = "";
//            this.toAccount = "";
//            this.fromAccount = "";
//            this.txnPassword = "";
//            this.toAccount = "";
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "CloseAccountSubmitRequest"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
///**
// * 
// * Close account submit response class.
// */
//def.data.service_entities.CloseAccountSubmitResponse = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            var _this = this;
//            baseCtor.call(this);
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "CloseAccountSubmitResponse"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
//
///**
// * 
// * Part Withdrawal Proceed request class.
// */
//def.data.service_entities.PartWithdrawProceed = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            var _this = this;
//            baseCtor.call(this);
//
//            this.amount = "";
//            this.toAccount = "";
//            this.fromAccount = "";
//            this.revisedDepositAmount = "";
//            this.revisedMaturityAmount = "";
//            this.interestRate = "";
//            this.projectedInterest = "";
//            this.penaltyCharge = "";
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "PartWithdrawProceedRequest"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
///**
// * 
// * Part Withdrawal Proceed response class.
// */
//def.data.service_entities.PartWithdrawProceedResponse = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            var _this = this;
//            baseCtor.call(this);
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "PartWithdrawProceedResponse"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
///**
// * 
// * Part Withdrawal Submit request class.
// */
//def.data.service_entities.PartWithdrawSubmit = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            var _this = this;
//            baseCtor.call(this);
//
//            this.amount = "";
//            this.toAccount = "";
//            this.fromAccount = "";
//            this.txnPassword = "";
//            this.revisedDepositAmount = "";
//            this.revisedMaturityAmount = "";
//            this.interestRate = "";
//            this.projectedInterest = "";
//            this.penaltyCharge = "";
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "PartWithdrawSubmitRequest"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
//
///**
// * 
// * Part Withdrawal submit response class.
// */
//def.data.service_entities.PartWithdrawSubmitResponse = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            var _this = this;
//            baseCtor.call(this);
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "PartWithdrawSubmitResponse"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
///**
// * 
// * Account renewal Proceed request class.
// */
//def.data.service_entities.AccountRenewalProceed = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            var _this = this;
//            baseCtor.call(this);
//
//            this.amount = "";
//            this.tenureMonths = "";
//            this.toAccount = "";
//            this.depositAmount = "";
//            this.maturityAmount = "";
//            this.maturityDate = "";
//            this.interestRate = "";
//            this.projectedInterest = "";
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "AccountRenewalProceed"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
///**
// * 
// * Account renewal Proceed response class.
// */
//def.data.service_entities.AccountRenewalProceedResponse = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            var _this = this;
//            baseCtor.call(this);
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "AccountRenewalProceedResponse"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
///**
// * 
// * Account renewal Submit request class.
// */
//def.data.service_entities.AccountRenewalSubmit = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            var _this = this;
//            baseCtor.call(this);
//
//            this.amount = "";
//            this.tenureMonths = "";
//            this.toAccount = "";
//            this.txnPassword = "";
//            this.depositAmount = "";
//            this.maturityAmount = "";
//            this.interestRate = "";
//            this.projectedInterest = "";
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "AccountRenewalSubmit"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
//
///**
// * 
// * Account renewal submit response class.
// */
//def.data.service_entities.AccountRenewalSubmitResponse = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            var _this = this;
//            baseCtor.call(this);
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "AccountRenewalSubmitResponse"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
//
///**
// * 
// * Account Statement Proceed request class.
// */
//def.data.service_entities.AccountStatementProceed = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            var _this = this;
//            baseCtor.call(this);
//
//            this.account = {};
//            this.fromDate = "";
//            this.toDate = "";
//            this.addressType = "";
//            this.postalAddress = "";
//            this.email = "";
//
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "AccountStatementProceed"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
//
///**
// * 
// * Bill Payment Proceed response class
// */
//def.data.service_entities.AccountStatementProceedResponse = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "AccountStatementProceedResponse"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
//
///**
// * 
// * Bill Payment Proceed request class.
// */
//def.data.service_entities.AccountStatementSubmit = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            var _this = this;
//            baseCtor.call(this);
//
//            this.account = {};
//            this.fromDate = "";
//            this.toDate = "";
//            this.addressType = "";
//            this.postalAddress = "";
//            this.email = "";
//            this.txnPassword = "";
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "AccountStatementSubmit"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
//
///**
// * 
// * Funds Transfer Proceed response class
// */
//def.data.service_entities.AccountStatementSubmitResponse = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "AccountStatementSubmitResponse"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
//
///**
// * 
// * Check List request class
// */
//def.data.service_entities.Checks = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "Checks"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        },
//    }
//});
//
///**
// * 
// * Check List response class
// */
//def.data.service_entities.CheckListResponse = def.data.entities.CheckList.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "CheckListResponse"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    }
//}, def.data.service_entities.BaseInterface);
//
///*
// * Check Book Request request class 
// */
//def.data.service_entities.CheckRequestProceed = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            var _this = this;
//            baseCtor.call(this);
//
//            this.account = {};
//            this.leavesCount = "";
//            this.leafType = "";
//            this.addressType = "";
//            this.postalAddress = "";
//            this.branchAddress = "";
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "CheckRequestProceedRequest"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
//
///**
// * 
// * Check Request Proceed response class
// */
//def.data.service_entities.CheckRequestProceedResponse = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "CheckRequestProceedResponse"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//
//});
//
//
///*
// * Check Book Request request class 
// */
//def.data.service_entities.CheckRequestSubmit = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            var _this = this;
//            baseCtor.call(this);
//
//            this.account = {};
//            this.leavesCount = "";
//            this.leafType = "";
//            this.addressType = "";
//            this.postalAddress = "";
//            this.txnPassword = "";
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "CheckRequestSubmitRequest"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
//
///**
// * 
// * Check Request Submit response class
// */
//def.data.service_entities.CheckRequestSubmitResponse = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "CheckRequestSubmitResponse"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
//
//
///*
// * Stop Check Request request class 
// */
//def.data.service_entities.StopCheckProceed = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            var _this = this;
//            baseCtor.call(this);
//
//            this.checkNumber = "";
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "StopCheckProceed"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
//
///**
// * 
// * Stop Check Proceed response class
// */
//def.data.service_entities.StopCheckProceedResponse = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "StopCheckProceedResponse"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
//
//
///*
// * Stop Check request class 
// */
//def.data.service_entities.StopCheckSubmit = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            var _this = this;
//            baseCtor.call(this);
//
//            this.checkNumber = "";
//            this.txnPassword = "";
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "StopCheckSubmit"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
//
///**
// * 
// * Stop Check Submit response class
// */
//def.data.service_entities.StopCheckSubmitResponse = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "StopCheckSubmitResponse"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
//
//
///*
// * Stop Check Request request class 
// */
//def.data.service_entities.RevokeStopCheckProceed = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            var _this = this;
//            baseCtor.call(this);
//
//            this.checkNumber = "";
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "RevokeStopCheckProceedRequest"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
//
///**
// * 
// * Stop Check Proceed response class
// */
//def.data.service_entities.RevokeStopCheckProceedResponse = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "RevokeStopCheckProceedResponse"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
//
//
///*
// * Stop Check request class 
// */
//def.data.service_entities.RevokeStopCheckSubmit = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            var _this = this;
//            baseCtor.call(this);
//
//            this.checkNumber = "";
//            this.txnPassword = "";
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "RevokeStopCheckSubmitRequest"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
//
///**
// * 
// * Stop Check Submit response class
// */
//def.data.service_entities.RevokeStopCheckSubmitResponse = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "RevokeStopCheckSubmitResponse"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
//
//
///**
// * 
// * Search Products result class.
// */
//def.data.service_entities.SearchLoanProducts = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            var _this = this;
//            baseCtor.call(this);
//
//            this.loanType = "";
//            this.propertyType = "";
//            this.projectStatus = "";
//            this.totalCost = "";
//            this.loanAmount = "";
//            this.loanTermMonths = "";
//            this.interestRate = "";
//            this.monthlyIncome = "";
//            this.monthlyExpenditure = "";
//            this.ownershipType = "";
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "ProductLoanSearchResult"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
//
///**
// * 
// * Search Products result response class
// */
//def.data.service_entities.ProductLoanSearchResultResponse = def.data.entities.ApplyHomeLoanProductList.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "ProductLoanSearchResultResponse"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
//
///**
// * 
// * Search Products result class.
// */
//def.data.service_entities.SearchOpenTimeDepositProducts = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            var _this = this;
//            baseCtor.call(this);
//
//            this.duration = "";
//            this.frequency = "";
//            this.amount = "";
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "SearchOpenTimeDepositsResult"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
//
///**
// * 
// * Search Products result response class
// */
//def.data.service_entities.SearchOpenTimeDepositsResponse = def.data.entities.OpenTimeDepositProductList.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "SearchOpenTimeDepositsResponse"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
//
///**
// * 
// * CustomerCashFlowDetails result class.
// */
//def.data.service_entities.CustomerCashFlowDetails = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            var _this = this;
//            baseCtor.call(this);
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "CustomerCashFlowDetails"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
//
///**
// * 
// * CustomerCashFlowDetails result class.
// */
//def.data.service_entities.CustomerCashFlowDetailsResponse = def.data.entities.CustomerCashFlow.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            var _this = this;
//            baseCtor.call(this);
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "CustomerCashFlowDetailsResponse"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
//
///**
// * 
// * Customer Assests and  Liabilities result class.
// */
//def.data.service_entities.CustomerAssestsLiabilities = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            var _this = this;
//            baseCtor.call(this);
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "CustomerAssestsLiabilities"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
//
///**
// * 
// * Customer Assests and Liabilities Response result class.
// */
//def.data.service_entities.CustomerAssestsLiabilitiesResponse = def.data.entities.CustomerAssestsLiabilities.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            var _this = this;
//            baseCtor.call(this);
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "CustomerAssestsLiabilitiesResponse"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
//
///**
// * 
// * Customer Employer result class.
// */
//def.data.service_entities.CustomerEmployer = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            var _this = this;
//            baseCtor.call(this);
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "CustomerEmployer"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
//
///**
// * 
// * Customer Assests and Liabilities Response result class.
// */
//def.data.service_entities.CustomerEmployerResponse = def.data.entities.CustomerEmployer.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            var _this = this;
//            baseCtor.call(this);
//
//            this.employerName = "";
//            this.status = "";
//            this.designation = "";
//            this.industry = "";
//            this.experience = "";
//            this.addressLine1 = "";
//            this.addressLine2 = "";
//            this.city = "";
//            this.state = "";
//            this.country = "";
//            this.zipCode = "";
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "CustomerEmployerResponse"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
//
//def.data.service_entities.CustomerCollateral = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            var _this = this;
//            baseCtor.call(this);
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "CustomerCollateral"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
//
///**
// * 
// * Customer Assests and Liabilities Response result class.
// */
//def.data.service_entities.CustomerCollateralResponse = def.data.entities.CustomerEmployer.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            var _this = this;
//            baseCtor.call(this);
//
//            this.employerName = "";
//            this.status = "";
//            this.designation = "";
//            this.industry = "";
//            this.experience = "";
//            this.addressLine1 = "";
//            this.addressLine2 = "";
//            this.city = "";
//            this.state = "";
//            this.country = "";
//            this.zipCode = "";
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "CustomerCollateralResponse"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
//
//
///**
// * 
// * Apply Home Loan Proceed request class.
// */
//def.data.service_entities.ApplyHomeLoanProceed = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            var _this = this;
//            baseCtor.call(this);
//
//            this.productName = "";
//            this.productDesc = "";
//            this.loanAmount = "";
//            this.interestRate = "";
//            this.term = "";
//            this.amortization = "";
//            this.productCode = "";
//            this.termsConditions = "";
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "ApplyHomeLoanProceed"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
//
///**
// * 
// * Apply Home Loan Proceed Response response class
// */
//def.data.service_entities.ApplyHomeLoanProceedResponse = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "ApplyHomeLoanProceedResponse"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
//
///**
// * Apply Home Loan Submit request class.
// */
//def.data.service_entities.ApplyHomeLoanSubmit = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            var _this = this;
//            baseCtor.call(this);
//
//            this.productName = "";
//            this.productDesc = "";
//            this.loanAmount = "";
//            this.interestRate = "";
//            this.term = "";
//            this.amortization = "";
//            this.productCode = "";
//            this.termsConditions = "";
//            this.acceptanceCheck = "";
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "ApplyHomeLoanSubmit"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
//
///**
// * Apply Home Loan Submit response class
// */
//def.data.service_entities.ApplyHomeLoanSubmitResponse = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "ApplyHomeLoanSubmitResponse"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
//
///**
// * Apply Open Time Depositt request class.
// */
//def.data.service_entities.ApplyOpenTimeDeposit = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            var _this = this;
//            baseCtor.call(this);
//
//            this.productId = "";
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "ApplyOpenTimeDeposit"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
//
///**
// * Apply Open Time Deposit response class
// */
//def.data.service_entities.ApplyOpenTimeDepositResponse = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//
//            this.productId = "";
//            this.productName = "";
//            this.depositAmount = "";
//            this.duration = "";
//            this.frequency = "";
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "ApplyOpenTimeDepositResponse"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
//
///**
// * 
// * Apply Home Loan Proceed request class.
// */
//def.data.service_entities.ApplyOpenTimeDepositProceed = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            var _this = this;
//            baseCtor.call(this);
//
//            this.productId = "";
//            this.productName = "";
//            this.fromAccount = "";
//            this.depositAmount = "";
//            this.duration = "";
//            this.frequency = "";
//            this.creditInterestTo = "";
//            this.interestCreditAccount = "";
//            this.creditMaturityTo = "";
//            this.maturityAmountTo = "";
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "ApplyOpenTimeDepositProceed"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
//
///**
// * 
// * Apply Home Loan Proceed Response response class
// */
//def.data.service_entities.ApplyOpenTimeDepositProceedResponse = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "ApplyOpenTimeDepositProceedResponse"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
//
///**
// * Apply Home Loan Submit request class.
// */
//def.data.service_entities.ApplyOpenTimeDepositSubmit = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            var _this = this;
//            baseCtor.call(this);
//
//            this.productId = "";
//            this.productName = "";
//            this.fromAccount = "";
//            this.depositAmount = "";
//            this.duration = "";
//            this.frequency = "";
//            this.creditInterestTo = "";
//            this.interestCreditAccount = "";
//            this.creditMaturityTo = "";
//            this.maturityAmountTo = "";
//            this.txnPassword = "";
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "ApplyOpenTimeDepositSubmit"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
//
///**
// * 
// * Apply Home Loan Proceed Response response class
// */
//def.data.service_entities.ApplyOpenTimeDepositSubmitResponse = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "ApplyOpenTimeDepositSubmitResponse"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
//
///**
// * Apply Home Loan Submit request class.
// */
//def.data.service_entities.CloseAccountSettlementAmountService = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            var _this = this;
//            baseCtor.call(this);
//
//            this.accNo = "";
//            this.amount = "";
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': function() {
//                    return "CloseAccountSettlementAmountService";//-" + _this.accNo;
//
//                }
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
//
///**
// * 
// * Apply Home Loan Proceed Response response class
// */
//def.data.service_entities.CloseAccountSettlementAmountServiceResponse = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "CloseAccountSettlementAmountServiceResponse"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
//
///**
// * 
// * Apply Home Loan Proceed request class.
// */
//def.data.service_entities.CloseAccountServiceProceed = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            var _this = this;
//            baseCtor.call(this);
//
//            this.transferFromAccount = "";
//            this.accountType = "";
//            this.amount = "";
//            this.settlementAmount = "";
//            this.reasonForClosure = "";
//            this.settlementMode = "";
//            this.transferToAccount = "";
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "CloseAccountServiceProceed"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
//
///**
// * 
// * Apply Home Loan Proceed Response response class
// */
//def.data.service_entities.CloseAccountServiceProceedResponse = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "CloseAccountServiceProceedResponse"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
//
///**
// * Apply Home Loan Submit request class.
// */
//def.data.service_entities.CloseAccountServiceSubmit = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            var _this = this;
//            baseCtor.call(this);
//
//            this.transferFromAccount = "";
//            this.accountType = "";
//            this.amount = "";
//            this.settlementAmount = "";
//            this.reasonForClosure = "";
//            this.settlementMode = "";
//            this.transferToAccount = "";
//            this.txnPassword = "";
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "CloseAccountServiceSubmit"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
//
///**
// * 
// * Apply Home Loan Proceed Response response class
// */
//def.data.service_entities.CloseAccountServiceSubmitResponse = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "CloseAccountServiceSubmitResponse"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
//
//
///**
// * 
// * Track Requests List request class
// */
//def.data.service_entities.Requests = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "TrackRequests"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        },
//    }
//});
//
///**
// * 
// * Bills List response class
// */
//def.data.service_entities.RequestsListResponse = def.data.entities.RequestsList.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "RequestsListResponse"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    }
//}, def.data.service_entities.BaseInterface);
//
///**
// * 
// * Branch List request class
// */
//def.data.service_entities.Branch = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "Branch"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        },
//    }
//});
//
///**
// * 
// * Branch List response class
// */
//def.data.service_entities.BranchListResponse = def.data.entities.BranchList.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "BranchListResponse"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    }
//}, def.data.service_entities.BaseInterface);
//
///**
// * 
// * Branch List request class
// */
//def.data.service_entities.Atm = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "Atm"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        },
//    }
//});
//
///**
// * 
// * Branch List response class
// */
//def.data.service_entities.AtmListResponse = def.data.entities.AtmList.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "AtmListResponse"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    }
//}, def.data.service_entities.BaseInterface);
//
///**
// * 
// * Branch List request class
// */
//def.data.service_entities.GetCardsForSelectedAccount = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//            var _this = this;
//            _this.accountNumber = "";
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': function() {
//                    return "BlockCardsDetail";//-" + _this.accountNumber;
//                }
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        },
//    }
//});
//
///**
// * 
// * Branch List response class
// */
//def.data.service_entities.BlockCardsDetailResponse = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "BlockCardsDetailResponse"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    }
//});
//
///**
// * 
// * Branch List request class
// */
//def.data.service_entities.BlockCards = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//            var _this = this;
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "BlockCards"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        },
//    }
//});
//
///**
// * 
// * Branch List response class
// */
//def.data.service_entities.BlockCardsResponse = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "BlockCardsResponse"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    }
//});
//
///**
// * 
// * Branch List request class
// */
//def.data.service_entities.BlockCardProceed = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//            var _this = this;
//
//            this.cardType = "";
//            this.debitAccount = "";
//            this.issuerName = "";
//            this.cardNumber = "";
//            this.name = "";
//            this.reason = "";
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "BlockCardProceed"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        },
//    }
//});
//
///**
// * 
// * Branch List response class
// */
//def.data.service_entities.BlockCardProceedResponse = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "BlockCardProceedResponse"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    }
//});
//
///**
// * 
// * Branch List request class
// */
//def.data.service_entities.BlockCardSubmit = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//            var _this = this;
//
//            this.cardType = "";
//            this.debitAccount = "";
//            this.issuerName = "";
//            this.cardNumber = "";
//            this.name = "";
//            this.reason = "";
//            this.txnPassword = "";
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "BlockCardSubmit"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        },
//    }
//});
//
///**
// * 
// * Branch List response class
// */
//def.data.service_entities.BlockCardSubmitResponse = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "BlockCardSubmitResponse"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    }
//});
//
///**
// * 
// * ATM Pin Request Proceed class
// */
//def.data.service_entities.AtmPinRequestProceed = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            var _this = this;
//            baseCtor.call(this);
//
//            this.account = {};
//            this.address = {};
//            this.accountNumber = '';
//            this.number = '';
//            this.name = '';
//            this.validFrom = '';
//            this.validTill = '';
//            this.servicePinRequestAddress = '';
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "AtmPinRequestProceed"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
//
///**
// * 
// * ATM Pin Request Proceed response class
// */
//def.data.service_entities.AtmPinRequestProceedResponse = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "AtmPinRequestProceedResponse"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//
//});
//
//
///*
// * Check Book Request request class 
// */
//def.data.service_entities.AtmPinRequestSubmit = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            var _this = this;
//            baseCtor.call(this);
//
//            this.account = {};
//            this.address = {};
//            this.accountNumber = '';
//            this.number = '';
//            this.name = '';
//            this.validFrom = '';
//            this.validTill = '';
//            this.servicePinRequestAddress = '';
//            this.txnPassword = "";
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "AtmPinRequestSubmit"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
//
///**
// * 
// * Check Request Submit response class
// */
//def.data.service_entities.AtmPinRequestSubmitResponse = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "AtmPinRequestSubmitResponse"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
//
///**
// * 
// * Accounts request class
// */
//def.data.service_entities.AtmCards = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//            var _this = this;
//            _this.selectedAccount = "";
//            this.category = "";
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
////                'payloadType': function() {
////                    return "AtmCards-" + _this.selectedAccount.number;
////                }
//                'payloadType':"AtmCards"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        },
//    }
//});
//
//
///**
// * 
// * Cards List response class
// */
//def.data.service_entities.AtmCardsListResponse = def.data.entities.CardsList.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "AtmCardsListResponse"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    }
//}, def.data.service_entities.BaseInterface);
//
//
///**
// * 
// * Branch List request class
// */
//def.data.service_entities.ReIssueCardProceed = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//            var _this = this;
//
//            this.cardType = "";
//            this.debitAccount = "";
//            this.issuerName = "";
//            this.cardNumber = "";
//            this.name = "";
//            this.reason = "";
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "ReIssueCardProceed"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        },
//    }
//});
//
///**
// * 
// * Branch List response class
// */
//def.data.service_entities.ReIssueCardProceedResponse = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "ReIssueCardProceedResponse"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    }
//});
//
///**
// * 
// * Branch List request class
// */
//def.data.service_entities.ReIssueCardSubmit = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//            var _this = this;
//
//            this.cardType = "";
//            this.debitAccount = "";
//            this.issuerName = "";
//            this.cardNumber = "";
//            this.name = "";
//            this.reason = "";
//            this.txnPassword = "";
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "ReIssueCardSubmit"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        },
//    }
//});
//
///**
// * 
// * Branch List response class
// */
//def.data.service_entities.ReIssueCardSubmitResponse = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "ReIssueCardSubmitResponse"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    }
//});
//
//
///**
// * 
// * Secret Questions List request class
// */
//def.data.service_entities.QuestionsList = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "SecretQuestionsListRequest"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        },
//    }
//});
//
///**
// * 
// * Secret Questions response class
// */
//def.data.service_entities.SecretQuestionsListResponse = def.data.entities.SecretQuestionsList.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "SecretQuestionsListResponse"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    }
//}, def.data.service_entities.BaseInterface);
//
///**
// * 
// * Customer Preferences request
// */
//def.data.service_entities.CustomerPreference = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            var _this = this;
//            baseCtor.call(this);
//            this.customerPreference = new def.data.entities.CustomerPreference();
//            ;
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "CustomerPreferenceRequest"
//            });
//
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        },
//    }
//});
//
///**
// * 
// * CustomerInfo response object.
// */
//def.data.service_entities.CustomerPreferenceResponse = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//
//            this.customerPreference = new def.data.entities.CustomerPreference();
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "CustomerPreferenceResponse"
//            });
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        },
//    }
//});
//
///**
// * 
// * Branch List request class
// */
//def.data.service_entities.OpenTimeDepositCompareProducts = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//            var _this = this;
//
//            this.products = [];
//            this.productFeatures = [];
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "OpenTimeDepositCompareProducts"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        },
//    }
//});
//
///**
// * 
// * Branch List response class
// */
//def.data.service_entities.OpenTimeDepositCompareProductsResponse = def.data.entities.CompareOpenTimeDepositProducts.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "OpenTimeDepositCompareProductsResponse"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    }
//});
//
///**
// * 
// * ValidateIdentity request
// */
//def.data.service_entities.ValidateIdentity= def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            var _this = this;
//            baseCtor.call(this);
//            this.govIdentity = new def.data.entities.GovIdentity();
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "ValidateIdentityRequest"
//            });
//
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        },
//    }
//});
//
///**
// * 
// * ValidateIdentity response object.
// */
//def.data.service_entities.ValidateIdentityResponse = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//
//            this.identityValid = '';
//            this.govIdentity = new def.data.entities.GovIdentity();
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "ValidateIdentityResponse"
//            });
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        },
//    }
//});
//
//
///**
// * 
// * Accept Privacy request
// */
//def.data.service_entities.AcceptPrivacy = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            var _this = this;
//            baseCtor.call(this);
//            this.userId = '';
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "AcceptPrivacyRequest"
//            });
//
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        },
//    }
//});
//
///**
// * 
// * Accept Privacy response object.
// */
//def.data.service_entities.AcceptPrivacyResponse = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "AcceptPrivacyResponse"
//            });
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        },
//    }
//});
//
///**
// * 
// * Registration Submit request
// */
//def.data.service_entities.UserRegistrationSubmit = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            var _this = this;
//            baseCtor.call(this);
//            this.customerPreference = new def.data.entities.CustomerPreference();
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "UserRegistrationSubmitRequest"
//            });
//
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        },
//    }
//});
//
///**
// * 
// * Registration Submit response object.
// */
//def.data.service_entities.UserRegistrationSubmitResponse = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//            this.customerPreference = new def.data.entities.CustomerPreference();
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "UserRegistrationSubmitResponse"
//            });
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        },
//    }
//});
//
//
///**
// * 
// * Password Policy List request class
// */
//def.data.service_entities.PasswordPolicyList = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "PasswordPolicyListRequest"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        },
//    }
//});
//
///**
// * 
// * Password Policy response class
// */
//def.data.service_entities.PasswordPolicyListResponse = def.data.entities.PasswordPolicyList.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "PasswordPolicyListResponse"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    }
//}, def.data.service_entities.BaseInterface);
//
//
///**
// * 
// * Privacy Policy List request class
// */
//def.data.service_entities.PrivacyPolicy = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "PrivacyPolicyRequest"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        },
//    }
//});
//
///**
// * 
// * Password Policy response class
// */
//def.data.service_entities.PrivacyPolicyResponse = def.data.entities.PrivacyPolicy.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "PrivacyPolicyResponse"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    }
//}, def.data.service_entities.BaseInterface);
//
//
///**
// * 
// * Apply Home Loan Compare Products request class
// */
//def.data.service_entities.ApplyHomeLoanCompareProducts = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//            var _this = this;
//
//            this.products = [];
//            this.productFeatures = [];
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "ApplyHomeLoanCompareProducts"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        },
//    }
//});
//
///**
// * 
// * Apply Home Loan Compare Products response class
// */
//def.data.service_entities.ApplyHomeLoanCompareProductsResponse = def.data.entities.CompareApplyHomeLoanProducts.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "ApplyHomeLoanCompareProductsResponse"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    }
//});
//
///**
// * 
// * Validate Login Password request
// */
//def.data.service_entities.ValidateLoginPassword= def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            var _this = this;
//            baseCtor.call(this);
//            this.password = new def.data.entities.LoginPassword();
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "ValidateLoginPasswordRequest"
//            });
//
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        },
//    }
//});
//
///**
// * 
// * ValidatePassword response object.
// */
//def.data.service_entities.ValidateLoginPasswordResponse = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//
//            this.password = new def.data.entities.LoginPassword();
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "ValidateLoginPasswordResponse"
//            });
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        },
//    }
//});
//
///**
// * 
// * Validate Transaction Password request
// */
//def.data.service_entities.ValidateTransactionPassword= def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            var _this = this;
//            baseCtor.call(this);
//            this.password = new def.data.entities.TransactionPassword();
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "ValidateTransactionPasswordRequest"
//            });
//
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        },
//    }
//});
//
///**
// * 
// * ValidatePassword response object.
// */
//def.data.service_entities.ValidateTransactionPasswordResponse = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//
//            this.password = new def.data.entities.TransactionPassword();
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "ValidateTransactionPasswordResponse"
//            });
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        },
//    }
//});
//
///**
// * 
// * Preferred Time request class
// */
//def.data.service_entities.PreferredTimeRequest = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "PreferredTimeRequest"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        },
//    }
//});
//
///**
// * 
// * Bills List response class
// */
//def.data.service_entities.PreferredTimeResponse = def.data.entities.PreferredTimeList.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "PreferredTimeResponse"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    }
//}, def.data.service_entities.BaseInterface);
//
///**
// * 
// * Future transfer delete Proceed request class.
// */
//def.data.service_entities.DeleteFutureTransferProceed = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            var _this = this;
//            baseCtor.call(this);
//
//            this.id = "";
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "DeleteFutureTransferProceed"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
//
///**
// * 
// * Bill Payment Proceed response class
// */
//def.data.service_entities.DeleteFutureTransferProceedResponse = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "DeleteFutureTransferProceedResponse"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    }
//}, def.data.service_entities.BaseInterface);
//
//
///**
// * 
// * Offer Acceptance request class
// */
//def.data.service_entities.OfferAcceptanceRequest = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//            this.offerId = "",
//            this.interval = "",
//            this.date = "",
//            this.status = ""
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "OfferAcceptanceRequest"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        },
//    }
//});
//
///**
// * 
// * Offer Acceptance response class
// */
//def.data.service_entities.OfferAcceptanceResponse = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "OfferAcceptanceResponse"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    }
//}, def.data.service_entities.BaseInterface);
//
///**
// * 
// * Contact Us request class
// */
//def.data.service_entities.BankContactDetails = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            var _this = this;
//            baseCtor.call(this);
//            
//            this.areaCode = "";
//            
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': function() {
//                    return "BankContactDetails";//-" + _this.areaCode;
//
//                }
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    }
//});
//
///**
// * 
// * Contact Us response class
// */
//def.data.service_entities.BankContactDetailsResponse = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "BankContactDetailsResponse"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    }
//}, def.data.service_entities.BaseInterface);
//
//
///**
// * 
// * Alerts List request class
// */
//def.data.service_entities.AlertsList = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "AlertsListRequest"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        },
//    }
//});
//
///**
// * 
// * Alerts List response class
// */
//def.data.service_entities.AlertsListResponse = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "AlertsListResponse"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    }
//}, def.data.service_entities.BaseInterface);
//
//
///**
// * 
// * Modify Alerts
// */
//def.data.service_entities.ModifyAlertRequest = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            var _this = this;
//            baseCtor.call(this);
//
//            this.id = '';
//            this.amount = '';
//            this.frequency = '';
//            this.alertType = '';
//            
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "ModifyAlertRequest"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    };
//});
//
//
///**
// * 
// * Alerts List response class
// */
//def.data.service_entities.ModifyAlertResponse = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "ModifyAlertResponse"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    }
//}, def.data.service_entities.BaseInterface);
//
//def.data.service_entities.GetActiveCardDetails = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            var _this = this;
//            baseCtor.call(this);
//            
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': function() {
//                    return "ActiveCardDetails";
//
//                }
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    }
//});
//
//def.data.service_entities.GetActiveCardDetailsResponse = def.data.service_entities.Base.inheritWith(function(base, baseCtor) {
//    return{
//        constructor: function(valueMap) {
//            baseCtor.call(this);
//            $.extend(this.properties, {
//                'payloadVersion': "0.1",
//                'payloadType': "GetActiveCardDetailsResponse"
//            });
//
//            if (valueMap) {
//                this.set(valueMap);
//            }
//        }
//    }
//}, def.data.service_entities.BaseInterface);