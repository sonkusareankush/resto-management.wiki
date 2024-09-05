Welcome to the resto-management wiki!

### deploy app via docs file using ng
command: ng build --output-path docs --base-href /resto-management/


### deploy prod build via docs file using ionic 
add below lines in angular. for custom output path and basehref other wise files will get saved in www defualt ionic folder
"configurations": {
            "production": {
              "outputPath": "docs", 
              "baseHref": "/resto-management/",       
command: ionic build --configuration=production

https://youtu.be/F3HbnbT1Maw?si=kSH9Ppa1ra2sCRm9