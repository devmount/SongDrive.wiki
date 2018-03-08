Useful code snippets that come in handy while developing SongDrive.

## Add field to all setlists
```
setlistsRef.on('child_added', function(snapshot) {
    snapshot.ref.update({ newfield: '' })
})
```

## Update all songs at once
```
songsRef.once('value', function(snapshot) {
  for (var id in snapshot.val()) {
    var content = snapshot.val()[id].content
    var lines = content.split('\n')
    var newLines = []
    lines.forEach(function(line) {
      // identify chord lines
      if (isChordLine(line)) {
        // only add text lines to new content
        newLines.push(line + '  ')
      } else {
        newLines.push(line)
      }
    }, this)
    var newSong = snapshot.val()[id]
    newSong.content = newLines.join('\n')
    console.log(newSong)
    songsRef.child(id).update(newSong)
  }
})
```

## Add a new user
```
usersRef.child('previouslygeneratedauthkey').set({
  name: 'Name',
  email: 'mail@example.com'
});
```