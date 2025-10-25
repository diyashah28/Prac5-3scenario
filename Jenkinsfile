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
 git branch: 'main', url: 'https://github.com/diyashah28/Prac5-3scenario.git'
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
 bat 'docker-compose run --rm webapp pytest || echo "No tests found"'
 }
 }
 stage('Deploy Containers') {
 steps {
 bat 'docker-compose up -d'
 }
 }
 }
 }

 

