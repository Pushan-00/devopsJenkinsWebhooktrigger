Pipeline{
  agent any
  stages{
    stage ("Build")
    {
      steps{
        bat "javac main.java"
      }
    }
    stage ("Test"){
      steps{
        bat "java main.java"
      }
    }
  }
}
