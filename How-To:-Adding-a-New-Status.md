# How to Add a New Status

### 1.  Modify `seclab.go`.

In `func main()`, change:

<pre>
...

if len(os.Args)%4 != {
        fmt.Fprintf(os.Stderr, "usage: seclab key [dest open closed coffee <b>NEWSTATE</b> [..]]\n")
        return
}

...
</pre>

Change iterator step value:

<pre>
...

for i := 2; i+2 < len(os.Args); i += <b>VAL</b> {

...
</pre>

Add new argument and modify Backend parameters:

<pre>
        ...

        <b>NEW</b>file := os.Args[i+<b>PARAMVAL</b>]
        s.AddBackend(backend.New(dest, openfile, closedfile, coffeefile, <b>NEW</b>file))

        ...
</pre>

<hr>

### 2. Modify `server/server.go`.

Add a new byte:

<pre>
      ...

      reqClose    = 0x00
      reqCoffee   = 0xcc
      req<b>NEW</b>      = 0x<b>VALID-BYTECODE</b>
      reqKeygen   = 0xaa

      ...
</pre>

Create a new status function:

<pre>
...

func (s *server) <b>FUNCNAME</b> error {
        for _, b := range s.backend {
 		if err := b.<b>NAME</b>(); err != nil {
 			return err
                }
        return nil
}

...
</pre>

Modify dispatchRequest function:

<pre>
...

	} else if status == req<b>NAME</b> {
		outLog.Print("Received request: close")
		return []byte{respAllGood}, s.<b>FUNCNAME</b>()
	} else if status == reqKeygen {

...
</pre>

<hr>

### 3. Modify `backend/backend.go`.

Add new function to Backend interface and fileBackend struct:

<pre>
...

type Backend interface {
 	Open() error
 	Close() error
 	Coffee() error
 	<b>NAME</b>() error
}

type fileBackend struct {
 	linkPath   string
 	openPath   string
 	closedPath string
	coffeePath string
	<b>NAME</b>Path string
}

...
</pre>

Modify creation of new Backend instance to include new status image path:

<pre>
...

func New(linkPath, openPath, closedPath, coffeePath string, <b>NAME</b>Path string) Backend {
 	return &fileBackend{
 		linkPath:   linkPath,
 		openPath:   openPath,
 		closedPath: closedPath,
 		coffeePath: coffeePath,
 		<b>NAME</b>Path: <b>NAME</b>Path,
 	}
}

...
</pre>

Create new fileBackend function:

<pre>
...

func (b *fileBackend) <b>NAME</b>() error {
	return atomicLink(b.<b>NAME</b>Path, b.linkPath)
}

...
</pre>

<hr>

### 4. Modify `server/server_test.go`.

Create new countingBackend function:

<pre>
...

func (b *countingBackend) <b>NAME</b>() error {
	b.numClose += 1
	return nil
}

...
</pre>

Create new errorBackend function:

<pre>
...

func (b *errorBackend) <b>NAME</b>() error {
	return errors.New("<b>NAME</b> error")
}

...
</pre>

<hr>

### 5. Modify `backend/backend_test.go`.

Modify backend object within TestBadPaths function to add new parameter and execute new test function:

<pre>
...

func TestBadPaths(t *testing.T) {
	b := backend.New("fakelink", "fakeopen", "fakeclose", "fakecoffee", "<b>NAME</b>")
	if err := b.Open(); err == nil {

...

	if err := b.<b>NAME</b>(); err == nil {
		t.Error("Expected LineError")
	}

...
</pre>

Make necessary changes to TestLink function:

<pre>
...

	closed := filepath.Join(tempDir, "close.txt")
	coffee := filepath.Join(tempDir, "coffee.txt")
	<b>NAME</b> := filepath.Join(tempDir, "<b>NAME</b>.txt")
	if err := ioutil.WriteFile(open, []byte("Lab Open"), 0644); err != nil {

...

	if err := ioutil.WriteFile(<b>NAME</b>, []byte("<b>STATUS MSG</b>"), 0644); err != nil {
		t.Fatalf("WriteFile: %v", err)
	}

...

	b := backend.New(link, open, closed, coffee, <b>NAME</b>)

...

	// Try to <b>NAME</b>
	if err := b.<b>NAME</b>(); err != nil {
		t.Error(err)
	}
	data, err = ioutil.ReadFile(link)
	if err != nil {
		t.Error(err)
	} else if bytes.Compare(data, []byte("<b>STATUS MSG</b>")) != 0 {
		t.Error("Expected <b>STATUS MSG</b>, got", string(data))
	}
}
</pre>

<hr>

### 6. Copy badge file and change perms.

1. Create badge from <pre>https://img.shields.io/badge/lab-<b>NAME</b>-<b>8D6E63</b>.svg</pre>

(<b>8D6E63</b> can be tweaked to some other hex color)

2. Copy badge file to `/var/www/seclab/`

3. Create compressed version:
<pre>zopfli <b>FILENAME<b></pre>

4. Make sure permissions are set correctly:
<pre>sudo chown seclab:seclab <b>FILENAME</b></pre>

<hr>

### 7. Success

Profit!

👍 👍 👍 👍 👍 👍 👍