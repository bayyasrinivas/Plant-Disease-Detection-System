# Code Citations

## License: Apache_2_0
https://github.com/CS-SI/SafeScale/tree/7b5576e2aa84e21e0877423d9384ea7ad1c49f82/doc/TENANTS.md

import tensorflow as tf

# Load the model using the original environment
model = tf.keras.models.load_model('PlantDisease_Model (1).h5')

# Save the model again
model.save('PlantDisease_Model.h5')

