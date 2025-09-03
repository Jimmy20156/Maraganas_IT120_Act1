 1  cd Desktop
    2  mkdir Maraganas_IT120_Act1
    3  cd Maraganas_IT120_Act1
    4  git remote origin
    5  git remote
    6  git remote add origin https://github.com/Jimmy20156/Maraganas_IT120_Act1.git
    7  git init
    8  ls
    9  touch Profile.txt
   10  touch Education.txt
   11  touch Background.txt
   12  touch Readme.txt
   13  Touch Test.py
   14  ls
   15  nano Profile.txt
   16  nano Education.txt
   17  nano Background.txt
   18  nano Test.py
   19  git add .
   20  git commit -m "creating the folder and the files"
   21  git branch Maraganas_B1
   22  git branch Maraganas_B2
   23  git branch Maraganas_B3
   24  git branch Maraganas_B4
   25  git checkout Maraganas_B1
   26  nano Profile.txt
   27  history
   28  nano Readme.txt
   29  git add .
   30  git commit -m "ammend the Profile.txt and add the command to the Readme.txt"
   31  git checkout master
   32  git checkout Maraganas_B1 -- Profile.txt
   33  cat Profile.txt
   34  git add .
   35  git commit -m "merge the profile.txt from Branch Maraganas_B1"
   36  git checkout Maraganas_B2
   37  nano Education.txt
   38  history
   39  nano Readme.txt
   40  git add .
   41  git commit -m "ammend the Education.txt and add the command to the Readme.txt"
   42  git checkout master
   43  git checkout Maraganas_B2 -- Background.txt
   44  git status
   45  git add .
   46  git add .
   47  git commit -m "merge the Education.txt from Branch Maraganas_B2"
   48  ls
   49  cat Eduaction.txt
   50  cat Education.txt
   51  git checkout Maraganas_B2
   52  cat Education.txt
   53  git add .
   54  git commit -m "ammend the Education.txt"
   55  git checkout master
   56  cat Education.txt
   57  git checkout Maraganas_B2 -- Education.txt
   58  cat Education.txt
   59  git add .
   60  git commit -m "merge the Education.txt from Branch Maraganas_B2"
   61  git checkout Maraganas_B3
   62  nano Background.txt
   63  rm Test.py
   64  git status
   65  history
   66  nano Readme.txt
   67  git add .
   68  git commit -m "ammend the Background.txt and remove the Test.py and add the command to the Readme.txt"
   69  git checkout master
   70  git checkout Maraganas_B3 -- Background.txt
   71  cat Background.txt
   72  git add .
   73  git commit -m "merge the Background.txt into the master from Branch Maraganas_B3"
   74  git checkout Maraganas_B4
   75  rm Test.py
   76  ls
   77  history
