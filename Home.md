Last login: Mon Mar 20 12:37:52 on ttys001
chengmac-cc:Lectures ong017$ cd ~/Repo/
chengmac-cc:Repo ong017$ wib down https://github.com/chengsoonong/didbits.wiki.git
Cloning into 'didbits.wiki'...
remote: Counting objects: 45, done.
remote: Total 45 (delta 0), reused 0 (delta 0), pack-reused 45
Unpacking objects: 100% (45/45), done.
chengmac-cc:Repo ong017$ ls
OptWok				didbits.wiki			motime
Private				digbeta				nbtidy
active-approx			digbeta-cikm16			notyetaccepted.github.io
acton				distgeom			organise
ag-challenge			feature-learning-paper		point-processes
almc				flickr-photo			redcross-oz
causality			frugal				sbb
closeddata			gantc				sparse-graph-prior
combinatorial_dimensions	gauge-bregman			spearman
crowdastro			isml16				squamata
crowdastro-data			isml2017			stream
dawei-research-doc		label-noise			urban
dcln				mclass-sky			watnu
didbits				mnemosyne			wib
chengmac-cc:Repo ong017$ cd didbits.wiki/
chengmac-cc:didbits.wiki ong017$ ls
Home.md				Miscellaneous.md		Prediction-vs-Causation.md
chengmac-cc:didbits.wiki ong017$ git cp Home.md Pilot-School.md
git: 'cp' is not a git command. See 'git --help'.

Did you mean one of these?
	am
	fsck
	gc
	grep
	help
	lg
	mv
	p4
	rm
chengmac-cc:didbits.wiki ong017$ cp Home.md Pilot-School.md
chengmac-cc:didbits.wiki ong017$ wib track Pilot-School.md 
chengmac-cc:didbits.wiki ong017$ atom Home.md 
chengmac-cc:didbits.wiki ong017$ less Pilot-School.md 
chengmac-cc:didbits.wiki ong017$ wib status
On branch master
Your branch is up-to-date with 'origin/master'.
Changes to be committed:
  (use "git reset HEAD <file>..." to unstage)

	new file:   Pilot-School.md

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git checkout -- <file>..." to discard changes in working directory)

	modified:   Home.md

chengmac-cc:didbits.wiki ong017$ wib ci "Moved pilot school schedule to sub-page. Added reading list"
[master 84ccecd] Moved pilot school schedule to sub-page. Added reading list
 2 files changed, 40 insertions(+), 47 deletions(-)
 rewrite Home.md (99%)
 copy Home.md => Pilot-School.md (100%)
chengmac-cc:didbits.wiki ong017$ wib up
Username for 'https://github.com': chengsoonong
Password for 'https://chengsoonong@github.com': 
remote: Invalid username or password.
fatal: Authentication failed for 'https://github.com/chengsoonong/didbits.wiki.git/'
Username for 'https://github.com': chengsoonong
Password for 'https://chengsoonong@github.com': 
remote: Invalid username or password.
fatal: Authentication failed for 'https://github.com/chengsoonong/didbits.wiki.git/'
chengmac-cc:didbits.wiki ong017$ git status
On branch master
Your branch is ahead of 'origin/master' by 1 commit.
  (use "git push" to publish your local commits)
nothing to commit, working tree clean
chengmac-cc:didbits.wiki ong017$ git push
Username for 'https://github.com': chengsoonong
Password for 'https://chengsoonong@github.com': 
remote: Invalid username or password.
fatal: Authentication failed for 'https://github.com/chengsoonong/didbits.wiki.git/'
chengmac-cc:didbits.wiki ong017$ less Home.md 

# Resources for learning

- [Machine Learning Pilot School](https://github.com/chengsoonong/didbits/wiki/Pilot-School.md)





# Further reading

## Quantitative Methods

- Jonathan Stray, A Curious Journalist's Guide to Data, 2016
  https://www.gitbook.com/book/towcenter/curious-journalist-s-guide-to-data/details

- John Winn, Christopher Bishop, Thomas Diethe, Model-Based Machine Learning, 2017
  http://www.mbmlbook.com/

- Robert E. Kass, Brian S. Caffo, Marie Davidian, Xiao-Li Meng, Bin Yu, Nancy Reid
  Ten Simple Rules for Effective Statistical Practice
  http://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1004961


## Reproducible Research

- Victoria Stodden1, Marcia McNutt2, David H. Bailey3, Ewa Deelman4, Yolanda Gil4, Brooks Hanson5, Michael A. Heroux6, John P.A. Ioannidis7, Michela Taufer8
  Enhancing reproducibility for computational methods, Science, 354 (6317), pp. 1240-1241, 2016
  http://science.sciencemag.org/content/354/6317/1240.full

- Andrew Gelman, Eric Loken,
  The garden of forking paths: Why multiple comparisons can be a problem, even when there is no “fishing expedition” or “p-hacking” and the research hypothesis was posited ahead of time
  http://www.stat.columbia.edu/~gelman/research/unpublished/p_hacking.pdf

- James M. Osborne , Miguel O. Bernabeu, Maria Bruna, Ben Calderhead, Jonathan Cooper, Neil Dalchau, Sara-Jane Dunn, Alexander G. Fletcher, Robin Freeman, Derek Groen, Bernhard Knapp, Greg J. McInerny, Gary R. Mirams, Joe Pitt-Francis, Biswa Sengupta, David W. Wright, Christian A. Yates, David J. Gavaghan, Stephen Emmott, Charlotte Deane
  Ten Simple Rules for Effective Computational Research
  http://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1003506

- Geir Kjetil Sandve , Anton Nekrutenko, James Taylor, Eivind Hovig
  Ten Simple Rules for Reproducible Computational Research
  http://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1003285




