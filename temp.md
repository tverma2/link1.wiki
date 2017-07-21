
***
constructDisplay: function () {
                var percentParam;

                if(this.offType == "percent"){
//                    this.$.offType.select("percent");
//                    this.displayTitle = this.amount+"% Off "+this.name;
//                    percentParam = this.amount;
//
//                    //dynamic setting minimum requiremment
//                    this.$.amountOff.setAttribute("min",10);
//                    this.$.amountOff.setAttribute("error-message","Minimum 10%");
//                    this.$.amountOff.validate();

                }

                else if(this.offType == "dollar"){
                    this.$.offType.select("dollar");
                    this.displayTitle = "$"+this.amount+" Off "+this.name;

                    //Don't need this anymore. Might break because entering the price is now optional
                    //percentParam = (this.amount*100)/this.price;

                    //dynamic setting minimum requiremment
                   // var minimum = (this.price * 0.1).toFixed(2);
                    var minimum = 1; //set the minimum amountOff to $1
                    this.$.amountOff.setAttribute("min",minimum);
                    this.$.amountOff.setAttribute("error-message","Minimum $"+minimum);
                    this.$.amountOff.validate();

                }
                else{
                    this.$.offType.select("free");
                    this.displayTitle = "Free Redemption of "+this.name;

                   // this.amount=this.price;
                    this.$.pointsNeeded.setAttribute("min",100); //set min points to 100
                    this.$.pointsNeeded.setAttribute("error-message","Minimum 100 Points");

                    percentParam = 100;

                    this.$.pointsNeeded.validate();
                }

                // ???
               // if(percentParam < 50) {
                    this.point = this.calculatePoint(this.amount);
               // }

//                else if(percentParam < 100){  // possibly not needed since we removed the percent option
//                    this.amount=0;
//                    this.$.amountOff.setAttribute("error-message","At most 50% off");
//
//                }

                //points calculation : For every dollar off you get 100 points
               // this.point = this.amountOff * 100;

                // Seth said that we don't need to set the discount limit to 50%
                //Does not allow you to set the amountOff greater than the price
//                if(this.amountOff > this.price) {
//                    this.amount=0;
//                    this.$.amountOff.setAttribute("error-message","Amount off cannot be greater than the price");
//                }
            },

            _pointsReadonly:function (e) {
                if (this.offType == "free"){
                    this.$.amountOff.hidden=true;
                }else{
                    this.$.amountOff.hidden=false;
                }
                return (this.offType != "free");
            },

            //points calculation
            calculatePoint: function(amount){
                var base, pointsMultiplier;
                //base for points
                //if(percent>=10 && percent<=20){
                    base = amount;


                //multipliers for points
                if(true){
                    pointsMultiplier=100;
                }
                return pointsMultiplier*base;
            },
            // See below for lifecycle callbacks
            ready: function() {

                //get all categories for offers
                this.$.offerCategories.generateRequest();

                //set percent/dollar selection
                if(this.amount == this.price){
                    this.offType = "free";
                }else if(this.amount>1){
                    this.offType = "dollar";
                }else{
                    this.amount = this.amount*100;
                    this.offType = "percent";
                }

                this._constructDisplay();

                //listen to category change
                this.$.category.addEventListener('iron-select', this.updateCategory.bind(this));

                if(this.new=="new-offer"){
                    this.$.codeMngBtn.hidden=true;
                }
            },
***

***
# # ## # 