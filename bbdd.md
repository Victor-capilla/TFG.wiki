# TEMAS


CREATE TABLE `temas` (
 `id` int(6) NOT NULL AUTO_INCREMENT,
 `id_cuenta` int(6) NOT NULL,
 `nombre` varchar(50) COLLATE latin1_spanish_ci NOT NULL,
 `mensajes` int(6) NOT NULL,
 `fecha_creacion` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
 `id_foro` int(6) DEFAULT NULL,
 `descripcion` varchar(1000) COLLATE latin1_spanish_ci DEFAULT NULL,
 PRIMARY KEY (`id`),
 UNIQUE KEY `nombre` (`nombre`),
 KEY `fk_temas_cuentas` (`id_cuenta`),
 KEY `fk_foros` (`id_foro`),
 CONSTRAINT `fk_foros` FOREIGN KEY (`id_foro`) REFERENCES `foros` (`id`),
 CONSTRAINT `fk_temas_cuentas` FOREIGN KEY (`id_cuenta`) REFERENCES `cuentas` (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=14 DEFAULT CHARSET=latin1 COLLATE=latin1_spanish_ci

# CUENTAS

CREATE TABLE `cuentas` (
 `id` int(6) NOT NULL AUTO_INCREMENT,
 `nombre` varchar(50) COLLATE latin1_spanish_ci NOT NULL,
 `mail` varchar(50) COLLATE latin1_spanish_ci NOT NULL,
 `foto_path` varchar(500) COLLATE latin1_spanish_ci DEFAULT NULL,
 `mensajes` int(100) DEFAULT NULL,
 `fecha_creacion` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
 `clave` varchar(50) COLLATE latin1_spanish_ci DEFAULT NULL,
 PRIMARY KEY (`id`),
 UNIQUE KEY `nombre` (`nombre`),
 UNIQUE KEY `mail` (`mail`),
 UNIQUE KEY `foto_path` (`foto_path`)
) ENGINE=InnoDB AUTO_INCREMENT=14 DEFAULT CHARSET=latin1 COLLATE=latin1_spanish_ci

# GRUPOS


CREATE TABLE `grupos` (
 `id` int(6) NOT NULL AUTO_INCREMENT,
 `nombre` varchar(50) COLLATE latin1_spanish_ci NOT NULL,
 `privilegios` tinyint(1) NOT NULL,
 PRIMARY KEY (`id`),
 UNIQUE KEY `nombre` (`nombre`)
) ENGINE=InnoDB AUTO_INCREMENT=2 DEFAULT CHARSET=latin1 COLLATE=latin1_spanish_ci


# MENSAJES


CREATE TABLE `mensajes` (
 `id` int(6) NOT NULL AUTO_INCREMENT,
 `id_cuenta` int(6) NOT NULL,
 `id_tema` int(6) NOT NULL,
 `fotos` varchar(1000) COLLATE latin1_spanish_ci DEFAULT NULL,
 `caracteres` int(6) NOT NULL,
 `fecha_creacion` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
 PRIMARY KEY (`id`),
 KEY `fk_mensajes_cuentas` (`id_cuenta`),
 KEY `fk_mensajes_temas` (`id_tema`),
 CONSTRAINT `fk_mensajes_cuentas` FOREIGN KEY (`id_cuenta`) REFERENCES `cuentas` (`id`),
 CONSTRAINT `fk_mensajes_temas` FOREIGN KEY (`id_tema`) REFERENCES `temas` (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=latin1 COLLATE=latin1_spanish_ci

# CUENTAS_GRUPOS


CREATE TABLE `cuentas_grupos` (
 `id` int(6) NOT NULL AUTO_INCREMENT,
 `id_cuenta` int(6) NOT NULL,
 `id_grupo` int(6) NOT NULL,
 PRIMARY KEY (`id`),
 KEY `fk_cuenta_cuentas_grupos` (`id_cuenta`),
 KEY `fk_grupo_cuentas_grupos` (`id_grupo`),
 CONSTRAINT `fk_cuenta_cuentas_grupos` FOREIGN KEY (`id_cuenta`) REFERENCES `cuentas` (`id`),
 CONSTRAINT `fk_grupo_cuentas_grupos` FOREIGN KEY (`id_grupo`) REFERENCES `grupos` (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=latin1 COLLATE=latin1_spanish_ci

# FOROS

CREATE TABLE `foros` (
 `id` int(6) NOT NULL AUTO_INCREMENT,
 `nombre` varchar(50) COLLATE latin1_spanish_ci NOT NULL,
 `mensajes` int(6) NOT NULL,
 PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=4 DEFAULT CHARSET=latin1 COLLATE=latin1_spanish_ci

# FOTOS

CREATE TABLE `fotos` (
 `id` int(6) NOT NULL AUTO_INCREMENT,
 `id_mensaje` int(6) NOT NULL,
 `extension` varchar(100) COLLATE latin1_spanish_ci NOT NULL,
 `tamaño` int(6) NOT NULL,
 `fecha_creacion` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
 PRIMARY KEY (`id`),
 KEY `fk_fotos_mensaje` (`id_mensaje`),
 CONSTRAINT `fk_fotos_mensaje` FOREIGN KEY (`id_mensaje`) REFERENCES `mensajes` (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=latin1 COLLATE=latin1_spanish_ci
