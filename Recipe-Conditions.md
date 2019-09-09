The following is a sample recipe type definition.
`{
      "input": {
         "files": [{'name': 'foo', 'media_types': ['image/tiff'], 'required': True, 'multiple': True}],
         "json": [{'name': 'bar', 'type': 'integer', 'required': False}]
      },
      "nodes": {
         "node_a": {
            "dependencies": [],
            "input": {
               "input_1": {"type": "recipe", "input": "foo"}
            },
            "node_type": {
               "node_type": "job",
               "job_type_name": "job-type-1",
               "job_type_version": "1.0",
               "job_type_revision": 1
            }
         },
         "node_b": {
            "dependencies": [{"name": "node_a", "acceptance": True}],
            "input": {
               "input_1": {"type": "recipe", "input": "foo"},
               "input_2": {"type": "dependency", "node": "node_a", "output": "output_1"}
            },
            "node_type": {
               "node_type": "job",
               "job_type_name": "job-type-2",
               "job_type_version": "2.0",
               "job_type_revision": 1
            }
         },
         "node_c": {
            "dependencies": [{"name": "node_b"}],
            "input": {
               "input_1": {"type": "recipe", "input": "bar"},
               "input_2": {"type": "dependency", "node": "node_b", "output": "output_1"}
            },
            "node_type": {
               "node_type": "condition",
                            "interface": {"files": [{"name": "input_2",
                                                     "media_types": ["image/tiff"],
                                                     "required": true,
                                                     "multiple": true}],
                                          "json": []},
                            "data_filter": {"filters": [{"name": "input_2",
                                                         "type": "media-type",
                                                         "condition": "==",
                                                         "values": ["image/tiff"]}]}}},
            }
         }
         "node_d": {
            "dependencies": [{"name": "node_c", "acceptance": True}],
            "input": {
               "input_1": {"type": "recipe", "input": "bar"},
               "input_2": {"type": "dependency", "node": "node_c", "output": "input_2"}
            },
            "node_type": {
               "node_type": "recipe",
               "recipe_type_name": "recipe-type-1",
               "recipe_type_revision": 5
            }
         }
      }
   }`
This definition takes a required file input named 'foo' and an optional json integer input named 'bar'.  
`"input": {
         "files": [{'name': 'foo', 'media_types': ['image/tiff'], 'required': True, 'multiple': True}],
         "json": [{'name': 'bar', 'type': 'integer', 'required': False}]
      }`
The first node in the recipe is a job node named 'node_a'. It has a job type with a file input creatively named 'input_1'.  It gets this input from the recipe's 'foo' input.  
`         "node_a": {
            "dependencies": [],
            "input": {
               "input_1": {"type": "recipe", "input": "foo"}
            },
            "node_type": {
               "node_type": "job",
               "job_type_name": "job-type-1",
               "job_type_version": "1.0",
               "job_type_revision": 1
            }
         }`
The job-type specified in 'node_a' produces an output named 'output_1' which is passed to the second node, 'node_b'. This node has a job type that takes two inputs, 'input_1' and 'input_2'. The former is connected to 'foo' from the recipe again and the latter is passed from 'output_1' of 'node_a'.
`         "node_b": {
            "dependencies": [{"name": "node_a", "acceptance": True}],
            "input": {
               "input_1": {"type": "recipe", "input": "foo"},
               "input_2": {"type": "dependency", "node": "node_a", "output": "output_1"}
            },
            "node_type": {
               "node_type": "job",
               "job_type_name": "job-type-2",
               "job_type_version": "2.0",
               "job_type_revision": 1
            }
         }`

`         "node_c": {
            "dependencies": [{"name": "node_b"}],
            "input": {
               "input_1": {"type": "recipe", "input": "bar"},
               "input_2": {"type": "dependency", "node": "node_b", "output": "output_1"}
            },
            "node_type": {
               "node_type": "condition",
                            "interface": {"files": [{"name": "input_2",
                                                     "media_types": ["image/tiff"],
                                                     "required": true,
                                                     "multiple": true}],
                                          "json": []},
                            "data_filter": {"filters": [{"name": "input_2",
                                                         "type": "media-type",
                                                         "condition": "==",
                                                         "values": ["image/tiff"]}]}}},
            }
         }`