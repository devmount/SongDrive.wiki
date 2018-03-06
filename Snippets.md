Useful code snippets that are handy while developing SongDrive.

## Add field to all childs of given reference
`setlistsRef.on('child_added', function(snapshot) {`
    `snapshot.ref.update({ creator: '8DfoOAcEpCWh5gsVGmyzDXVAsZV2' })`
`})`

## Update all songs at once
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