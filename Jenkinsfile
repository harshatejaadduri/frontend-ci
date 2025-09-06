@Library('jenkins-shared-libraries')_

def configMap = [
    component: "frontend",
    project: "roboshop"
]

if( ! env.BRANCH_NAME.equalsIgnoreCase('main') ){
    nodejsEKSPipeline(configMap)
}
else{
    echo "Proceed with PROD"
}
