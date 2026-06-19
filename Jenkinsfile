pipeline{

   any tool
   
   
   stages{
   stage{
   step('checkout')
   git : main, url:"https://github.com/bitcsedevops215/srcdest"
   }
   }
   
   stage{
   step('compile'){
   
   sh 'mvn compile'
   }
   }
   
   stage{
   step('Run'){
   
   sh 'mvn run'
   sh 'cat.dest.txt'
   }
   }
   
   post {
   success{
   echo 'succes'
   }
   }
   
   failure{
   echo 'failure'
   
   }
   }
   }
   }
