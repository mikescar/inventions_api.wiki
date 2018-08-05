There are a few operations available:

### GET /api/v1/bits
Returns array of bits `[{:id, :name},...]` you can use to build an invention.

### GET /api/v1/inventions/:id
Returns invention with that ID

### POST /api/v1/inventions
Creates a new invention, returns that invention, given these params:

Required:
* title (string)
* description (string)
* bit_ids (array of integers)

Optional: 
* email (string)
* username (string)
* materials (array of strings)

### PUT or PATCH /api/v1/inventions/:id
_NOTE: Does not create new resource using PUT and non-existent :id_

Using invention#create params above, returns the invention.

### DELETE /api/v1/inventions/:id
Deletes the invention.