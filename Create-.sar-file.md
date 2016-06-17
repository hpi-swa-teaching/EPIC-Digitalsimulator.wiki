```smalltalk
|packages installString zip|

packages := { 'EPIC-Core'. 'EPIC-GUI'. 'EPIC-LockDown'. 'EPIC-Main'. 'EPIC-Serialization'. 'EPIC-Simulation'. 'EPIC-Test'. 'BaselineOfEPIC'. 'EPIC-Documentation' } asOrderedCollection.
resources := { 'epic-resources' } asOrderedCollection.

zip := ZipArchive new.
installString := ''.
packages do: [ :package |
                mczStream := RWBinaryOrTextStream on: (String new: 10000).
                workingCopy := MCWorkingCopy forPackage: (MCPackage new name: package).
                version := workingCopy newVersion.
                version fileOutOn: mczStream.
                (zip addString: mczStream contents as: package , '.mcz') desiredCompressionLevel: 0.
                installString := installString, 'self fileInMonticelloZipVersionNamed: ''' , package, '.mcz''.', Character cr].
resources do: [ :resource |
		    zip addTree: Smalltalk imagePath match: [:e | e fullName startsWith:
    				Smalltalk imagePath , FileDirectory slash , resource].
			installString := installString, '(self membersMatching: ''' , resource , FileDirectory slash , 				'*.*'') do: [ :f | self extractMember: f].' ].

zip addString: installString as: 'install/preamble'.
zip writeToFileNamed: 'EPIC.sar'.
```