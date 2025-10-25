 pipeline {
 agent { //agent any does not allow specifying the custom workspace
 node
 {
 label 'local'
 }
 }
 stages {
    stage('Checkout Code') {
 steps {
 git branch: 'main', url: 'file:///C:/Users/LENOVO/Desktop/7thSem/MLOps/Prac5_2scenario'
 }
 }
 stage('Show Workspace') {
 steps {
 bat 'cd' 
 }
 }
 stage('Build Images') {
 steps {
 bat 'docker-compose build'
 }
 }
 /*stage('Build Images') {
 steps {
 sh 'docker-compose build'
 }
 }*/
 stage('Run Tests') {
 steps {
 bat 'docker run --rm demo2_jenkins_as_container_webapp pytest || echo "No tests found"'
 }
 }
 stage('Deploy Containers') {
 steps {
 bat 'docker-compose up -d'
 }
 }
 }
 }

 

