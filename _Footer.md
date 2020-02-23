VAMOS CON LA API!!!1111!!!!
Esta es la api de nuestro servidor hasta el momento, si alguno de los requisitos que nos habeis mandado no estan aun aqui signifixa que no lo hemos hecho, para no retrasaros, definidlos vosotros mismos y preguntarnos sobre ellos




getHabitacionPorId: 
ruta:@GetMapping("/getHabitacion/{id_cliente}") se espera que el parametro se pase en la ruta, podemos cambiarlo a que sea en formato JSON lo que nos envias
devuelto: HabitacionBean (tiene los siguientes atributos) private int id_habitacion; private int id_hotel; private String tipo_habitacion; 

public String getTareaPorId(@PathVariable int id_empleado) 
ruta:@GetMapping("/getTarea/{id_empleado}") se espera que el parametro se pase en la ruta, podemos cambiarlo a que sea en formato JSON lo que nos envias
devuelto: obj.add("id_TareaLista", tarea_id);obj.add("descripcionLista", descripcion);obj.addProperty("empleado_id", id_empleado); como su nombre indica son dos listas y otro atributo creo que no necesitais mas informacion que la de su nombre


public String recibirTarea(@RequestBody TareaBean nuevaTarea) 
ruta:@PostMapping("/recibirTarea")
pedido:Utilizamos TareaBean, los atributos necesarios son(con estos nombres):(int) id_empleado;(String) tipo_tarea(Cocinero o camarero),String lugar(formato HABITACION o "RESTAURANTE"+nombre/id, parece que realmente no hace falta diferenciarlo mas)
devuelto: obj.addProperty("incidencia_id", TareaDAO.recibirTarea(nuevaTarea)); pues eso se devuelve el incidencia_id en formato JSON

public void recibirServicio(@RequestBody ServicioBean nuevoServicio)
ruta:@PostMapping("/recibirServicio")
pedido:Utilizamos ServicioBean, los atributos necesarios son(con estos nombres): (String) lugar, (int)id_servicioHotel(de la consulta de los serviciosdelhotel consigues estos identificadores), (fecha, hora) estos dos no lo hagas de momento, 
int cliente_id,(y segun sea una cosa del restaurante o no, nos mandaran)   String platos; String items
devuelto: como se ve no devuelve nada solo 

public String darServiciosHotel()
reuta:@GetMapping("/getServiciosHotel")
pedido:nada
devuelto:obj.add("id_ServiciosHotel", id_ServiciosHotel);obj.add("DisponibilidaTotal", DisponibilidaTotal);son dos listas que devuelven los id_servicios y su disponibilidad respectivamente (tb vamos a devolver una lista con horas de inicio y otra con horas de fin pero tenemos que mejorarlo porq lo tenemos guardado como Time)


