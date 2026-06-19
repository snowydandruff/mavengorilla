pipeline{
	agent any
	stages{
		stage('Checkout'){
			steps{
			
				git 'https://github.com/snowydandruff/mavengorilla.git'
			}
			
		}
		stage('Compile'){
			steps{
				sh 'mvn compile'
			}
		}
		stage('Test'){
			steps{
				sh 'mvn test'
			}
		}
		stage('Package'){
			steps{
				sh 'mvn package'
			}
		}
	}
	post{
		success{
			echo 'Build successful'
		}
		failure{
			echo 'Build failed'
		}
	}
}
