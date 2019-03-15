function requestToken() {  
  
        $.ajax({  
            "async": true,  
            "crossDomain": true,  
            "url": "https://cors-anywhere.herokuapp.com/https://login.microsoftonline.com/189de737-c93a-4f5a-8b68-6f4ca9941912/oauth2/v2.0/token", // Pass your tenant name instead of sharepointtechie
            "method": "POST",  
            "headers": {  
                "content-type": "application/x-www-form-urlencoded"  
            },  
            "data": {  
                "grant_type": "client_credentials",  
                "client_id ": "32ced881-bb75-403c-895e-1a013db7d66f", //Provide your app id
                "client_secret": "nqrPHN8)%qbqhQGRX2847-+", //Provide your client secret genereated from your app
                "scope ": "https://graph.microsoft.com/.default"  
            },  
            success: function(response) {  
                console.log(response);  
                token = response.access_token;
               alert(token)
            }  
  
        })  
    }
